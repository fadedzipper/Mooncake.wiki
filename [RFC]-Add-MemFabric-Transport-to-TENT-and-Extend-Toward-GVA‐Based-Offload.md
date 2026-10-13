Welcome to the Mooncake wiki!
# [RFC] Add MemFabric Transport to TENT and Extend Toward GVA-Based Offload

## Summary

This RFC proposes integrating MemFabric into Mooncake TENT through a **1 + 1 + N** roadmap, progressively introducing point-to-point transfer, heterogeneous interconnect support, and GVA (Global Virtual Address, used to provide unified addressing for memory resources across nodes) memory access to extend Mooncake's capabilities.

- **1: Point-to-point transfer in homogeneous hardware clusters.** Provide memory registration, connection establishment, and READ/WRITE operations through standard TENT interfaces for clusters built from a single hardware type, such as Ascend, Kunpeng, or xServer over RDMA, reducing repeated integration work across platforms.
- **1: Point-to-point transfer in heterogeneous hardware clusters.** Support mixed clusters composed of different hardware types and device generations, using a unified TENT interface to transfer data between heterogeneous devices.
- **N: Extend application capabilities through unified addressing.** Use GVA to pool DRAM/HBM across nodes under a unified address space and access noncontiguous addresses without graph breaks. This provides a foundation for Engram, Decode KV Cache offload, layerwise Prefix Cache offload, and MoE weight offload, extending Mooncake with unified addressing capabilities.

## Motivation

### 1. Strengthen collaboration across the SGLang, MemFabric, and Mooncake ecosystems

SGLang is one of the leading inference frameworks, and its memory offload features are closely integrated with MemFabric's capabilities. Integrating MemFabric into Mooncake TENT can reuse this existing work and bring the SGLang, MemFabric, and Mooncake ecosystems together to support adoption and deployment by more key customers.

### 2. Unify point-to-point transfer support for homogeneous and heterogeneous hardware clusters

A unified MemFabric Transport provides standard TENT transfer capabilities for homogeneous clusters such as Ascend and Kunpeng, with further support for mixed clusters spanning different hardware types and device generations. MemFabric encapsulates hardware and communication protocol differences, allowing applications to reuse the same memory registration, batch transfer, and status query interfaces.

### 3. Extend TENT's application scope through a GVA pooling plugin

Future design work with the community will bring unified DRAM and HBM addressing to Mooncake, supporting Engram loading and access to scattered small data blocks without graph breaks. These capabilities will serve layerwise offload, Decode KV Cache offload, and MoE weight offload. Operator fusion and scheduling will further improve the efficiency of data loading and computation.

## Goals

The first PR aims to:

1. Add an optional `memfabric` transport while preserving compatibility with TENT's existing application interfaces and the way other backends are used.
2. Complete the full transfer lifecycle on Ascend (A2/A3/A5): memory registration → endpoint publication/resolution → READ/WRITE submission → terminal status polling → safe resource reclamation, and integrate it with Mooncake Store in Embedded mode.
3. Support batch requests and correctly handle multiple destinations, mixed READ/WRITE operations, submission failures, polling, peer failures, and shutdown.

## Non-Goals

The first PR's Mooncake Store integration covers **Embedded mode** only. Dummy–Real mode and standalone storage service mode are outside its scope.

## Architecture

The architecture integrates MemFabric into TENT as a transport backend and shows the direction for future GVA-based pooling and offload extensions. The first PR targets Ascend and integrates with Mooncake Store in Embedded mode; the other hardware support and GVA/offload capabilities shown in the diagram will be introduced progressively in subsequent work.

![image.png](https://raw.gitcode.com/ffmeng/ubs-io.wiki/files/9a1a154126a54948c711cde50bd5f2dda66d0969/MemFabric-1plus1plusN-Architecture.en-layerwise-20261013.png 'image.png')

## Proposed Design

### 1. Installation flow (install)

When TENT loads MemFabricTransport, the adapter initializes MF TRANS, creates a local instance, and publishes its actual listening endpoint to SegmentManager so that other nodes can resolve it.

~~~text
install(local_segment_name, metadata, ...)
  │
  ├─ MemFabricUnderApi::LoadLibrary()
  │    └─ dlopen("libmf_smem.so", RTLD_NOW | RTLD_GLOBAL)
  │       + bind 13 symbols with dlsym
  │
  ├─ Parse configuration and device information
  │    ├─ MF_PROTOCOL → parseDataOpType → config_.data_op_type
  │    ├─ Read TENT's top-level log_level configuration → SmemSetLogLevel
  │    └─ aclrtGetDevice() → device_id
  │
  ├─ SmemTransInit(device_id, 0)
  │    └─ Manage process-wide initialization references through g_init_ref_
  │
  ├─ SmemTransConfigInit(&cfg)
  │    ├─ cfg.role = SMEM_TRANS_BOTH
  │    ├─ cfg.deviceId = device_id
  │    ├─ cfg.dataOpType = config_.data_op_type
  │    └─ cfg.url = "host_ip:0"
  │
  ├─ SmemTransCreate(&cfg, 0) → handle_
  │
  ├─ SmemTransGetRpcPort(handle_, &port)
  │    └─ config_.store_url = "host_ip:actual_port"
  │
  ├─ publishLocalDevices()
  │    └─ metadata.segmentManager().updateLocal(...)
  │       └─ device_attrs["memfabric_unique_id"] = config_.store_url
  │
  └─ Set the advertised transfer capabilities
       └─ dram_to_dram / dram_to_gpu / gpu_to_dram / gpu_to_gpu
~~~

Here, `store_url` is the communication endpoint of the current MF TRANS instance, and `memfabric_unique_id` associates this endpoint with a TENT segment. Subsequent transfers use this attribute to locate the destination MF instance.

### 2. Transfer flow (submitTransferTasks)

Before transferring data, the application registers local memory through TENT, and the adapter calls `SmemTransRegisterMem` to register it with MF. When a batch is submitted, the adapter first resolves each request's destination MF endpoint, then builds the address and length arrays and calls the MF batch transfer interface.

~~~text
submitTransferTasks(sub_batch, request_list)
  │
  ├─ Call resolveDestUrl(request) for each request
  │    └─ metadata.segmentManager().withCachedSegment(target_id)
  │       └─ dest_url = device_attrs["memfabric_unique_id"]
  │
  ├─ Group requests by dest_url
  │    └─ Preserve the original request indices for each group
  │
  └─ For each transfer group
       ├─ Populate src_list / dest_list / size_list
       ├─ Construct smem_trans_batch_params_t
       │    └─ destUrl / srcList / destList / sizeList / batchSize / opcode
       ├─ SmemTransBatchCopy(handle_, &params, &batch_id)
       │    └─ Obtain an MF batch_id on successful submission; execution is asynchronous
       └─ Record each task's request, batch_id, and PENDING status
~~~

### 3. Interface mapping

Applications continue to use TENT's memory registration, batch submission, and status query interfaces. MemFabricTransport maps these operations to MF TRANS in the backend. In the table below, **MF_TE** refers to the MF TRANS interfaces and adapter logic used in this design.

| Standard TENT interface | MF_TE interface or adapter behavior | Status (√ / ×) |
| --- | --- | --- |
| `Transport::install(...)` | Load the library; `smem_trans_init/config_init/create/get_rpc_port`; publish the endpoint | √ |
| `Transport::addMemoryBuffer(desc, options)` | `smem_trans_register_mem(handle, addr, size, flags)` | √ |
| `Transport::removeMemoryBuffer(desc)` | `smem_trans_deregister_mem(handle, addr)` | √ |
| `Transport::allocateSubBatch(batch, max_size)` | Create a local `MemFabricSubBatch` and task containers | √ |
| `Transport::submitTransferTasks(batch, requests)` | Group requests and call `smem_trans_batch_copy(handle, params, &batch_id)` | √ |
| `Transport::getTransferStatus(batch, task_id, status)` | `smem_trans_batch_status_query`, with a shared cache of batch terminal states | √ |
| `Transport::freeSubBatch(batch)` | Release adapter tasks and caches | √ |
| `Transport::quiesce()` | Not currently overridden; inherits the base class's no-op implementation, which returns `Status::OK()` without stopping submissions or waiting for in-flight transfers to finish | × (no MF quiescence barrier implemented) |
| `Transport::uninstall()` | `smem_trans_destroy/uninit`, followed by unloading the dynamic library | √ |
| `Transport::allocateLocalMemory/freeLocalMemory` | Inherits the `Transport` base implementation, which allocates and frees memory through `Platform::getLoader()`; no MF-specific override | √ (reuses the base implementation) |
| `retryTransferTask / cancelTransferTask` | Not currently overridden; `supportsCancellation` retains the default capability declaration | × |

## Future Work

### 1. Mixed hardware clusters and Kunpeng support

Extend support to Kunpeng and enable mixed clusters spanning different hardware types and device generations. Provide unified point-to-point access for supported hardware and interconnect combinations, laying the foundation for heterogeneous memory pools.

### 2. GVA pooling plugin and Engram enablement

Provide a GVA pooling plugin with globally unified addressing and expose GVA memory access interfaces to upper layers. Enable NPUs to load Engram through GVA without graph breaks, avoiding decode graph breaks during loading and enabling an in-graph access path for Engram Store.

### 3. Additional pooling-based offload scenarios

Use GVA to access scattered small data blocks without graph breaks and extend support to the following scenarios. Combine operator fusion and scheduling with the optimization goal of hiding data loading overhead:

- **Layerwise Prefix Cache offload:** Support offloading by layer and in-graph loading.
- **Decode KV Cache offload:** Load noncontiguous KV data blocks on demand within the graph.
- **MoE weight offload:** Offload expert weights to the memory pool and load them on demand through NPU operators within the graph.
