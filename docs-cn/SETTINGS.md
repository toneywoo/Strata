# 引擎设置

> 译自 [docs/SETTINGS.md](../docs/SETTINGS.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

<!-- Generated from terminal/data/settings-register.json by tools/settings_register.py --docs. Do not edit by hand; change the register. -->

引擎从以 `STRATA_` 开头的环境变量读取它的设置。Terminal 与应用按你的硬件挑选，所以大多数人从不设置任何一个。
本页列出面向人的那些：关着直到你打开的开关，以及把较新的默认值带回更早行为的开关。其他设置用于测量与调试，保留在
`terminal/data/settings-register.json` 里。

数字或词语像任何环境变量一样设置，例如 `STRATA_KVA=1`。在 Terminal 里，`strata launch --set NAME=value`
把它放进模型的运行配置。

## 可以打开的开关（1053）

不设就是关。最后一列说明每一个在哪里有描述。

| 设置 | 值 | 适用于 | 描述于 |
|---|---|---|---|
| `STRATA_A770_GDN16` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_A770_GR16` | 数字 | Intel Arc | - |
| `STRATA_A770_MIRROR_CHECK` | 开 / 关 | Intel Arc | - |
| `STRATA_A770_MIRROR_KEEP` | 开 / 关 | Intel Arc | - |
| `STRATA_A770_Q4K` | 开 / 关 | Intel Arc | - |
| `STRATA_AD102_B6_EXTRA` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_AD102_GDN_COMMIT` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_AD102_GRAPH_GUARD` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_AD102_IQ_DOWN512` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_AD102_IQ_FIXED` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_AD102_IQ_GU512` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_AD102_RESIDENT_SLAB` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_AD102_SHARED_HEAD` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_AD102_TRUNK` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_ADAPT_FETCH_DMA` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_ADAPT_FETCH_MIN` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_ADAPT_OVERLAP` | 文本 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md), [DETAILS.md](../docs/DETAILS.md), [DETERMINISM.md](DETERMINISM.md) |
| `STRATA_ADAPT_REQUEST_SCOPED` | 开 / 关 | Intel Arc | - |
| `STRATA_AMD_COMMUNITY_TUNING` | 开 / 关 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_AMPERE_I8_WCACHE_MIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_ARENA_COPY_REGISTER` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_ARENA_FALLBACK_RESIDENT` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_ARENA_MMAP` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-10-03-community-2x-mi50/README.md) |
| `STRATA_ARENA_PIN_GIB` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [AMD_HIP.md](AMD_HIP.md), [BATCHING.md](../docs/BATCHING.md), [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_ARENA_RAM_WAIT_S` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_ARGMAX_MULTI` | 数字 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_ARGMAX_ROWS_SM70` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_ATTN_PRE75` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [NVIDIA_V100.md](NVIDIA_V100.md), [OLDER_GPUS.md](OLDER_GPUS.md), [README.md](../docs/bench-results/2026-10-04-rdna2-pre75-attention/README.md) |
| `STRATA_ATTN_PRE75_SLOTS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_ATTN_RS` | 数字 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_ATTN_SM60_HFMA2` | 开 / 关 | NVIDIA | - |
| `STRATA_ATTN_SM60_HYBRID` | 开 / 关 | NVIDIA | - |
| `STRATA_AUX_CPUS` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md), [INTEL.md](INTEL.md) |
| `STRATA_AUX_STAGER` | 数字 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md), [INTEL.md](INTEL.md), [README.md](../docs/bench-results/2026-10-08-community-2x-rtx3080-20gb-ud-q4-k-xl-512k-pool/README.md) |
| `STRATA_B70_SPEC_CAP` | 数字 | Intel Arc | - |
| `STRATA_B70_VHEAD` | 开 / 关 | Intel Arc | - |
| `STRATA_B70_VHEAD_Q6` | 开 / 关 | Intel Arc | - |
| `STRATA_B70_W4_MOEP` | 开 / 关 | Intel Arc | - |
| `STRATA_B70_W4_STREAM` | 开 / 关 | Intel Arc | - |
| `STRATA_BATCH_ASYNC_COMMIT` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_BATCH_DECODE_SHARE` | 数字 | NVIDIA 与 AMD、Intel Arc | [BATCHING.md](../docs/BATCHING.md), [QWEN4_35B.md](QWEN4_35B.md) |
| `STRATA_BATCH_DF2_FUSED_GRAPH` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_BATCH_FIXED_GRAPH` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_BATCH_ITL_MIN_CHUNK` | 数字 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_BATCH_ITL_TARGET_MS` | 数字 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_BATCH_MTP` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [BATCHING.md](../docs/BATCHING.md), [INTEL.md](INTEL.md) |
| `STRATA_BATCH_MTP_ATTN_SLOTS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_BATCH_MTP_FUSED` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_BATCH_MTP_WIDE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_BATCH_PLE_OVERLAP` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_BATCH_QSA_ATTN` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_BATCH_QSA_STREAM_OPT` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_BATCH_SIDE_MIXER` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_BATCH_WIDE_DF2` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_BATCH_YIELD_CHUNKS` | 数字 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md), [QWEN4_35B.md](QWEN4_35B.md) |
| `STRATA_BW_DF2_CHAIN` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_BW_Q4` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_BW_Q4_EXACT` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_CACHE_DIR` | 开 / 关 | Intel Arc | [INTEL_INT8_EXPERTS.md](INTEL_INT8_EXPERTS.md) |
| `STRATA_CACHE_MESSAGE_BOUNDARY` | 数字 | NVIDIA 与 AMD、Intel Arc | [MESSAGE_BOUNDARY_CACHE.md](../docs/MESSAGE_BOUNDARY_CACHE.md), [PROMPT_CACHE_TAIL.md](../docs/PROMPT_CACHE_TAIL.md) |
| `STRATA_CHUNKED_FILL` | 开 / 关 | Intel Arc | - |
| `STRATA_CKPT_ASYNC` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_CKPT_REREAD` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [KVA.md](KVA.md), [PROMPT_CACHE_TAIL.md](../docs/PROMPT_CACHE_TAIL.md) |
| `STRATA_CKPT_THREADS` | 开 / 关 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_CKPT_VRAM_SLOTS` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_COALESCE_COLD_DF2` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_COLD_OVERLAP` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [release-notes-0.2.0.md](../docs/release-notes-0.2.0.md) |
| `STRATA_COLD_TRACE` | 开 / 关 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_COPY_ENGINE` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_COPY_HIP_PRIO` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_CPU_GOVERNOR` | 开 / 关 | NVIDIA 与 AMD、Intel Arc、CPU | - |
| `STRATA_CUDA_PEER_P2P` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_CUDA_PEER_PINNED` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_CUDA_STACK_BYTES` | 开 / 关 | NVIDIA | - |
| `STRATA_DBG_GDN` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_DENSE_F32` | 数字 | NVIDIA | [COMMUNITY_BENCHMARKS.md](../docs/COMMUNITY_BENCHMARKS.md), [OLDER_GPUS.md](OLDER_GPUS.md), [README.md](../docs/bench-results/2026-10-12-p40-sm61-kernels/README.md) |
| `STRATA_DENSE_I8_TC` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DENSE_I8_TC_FUSE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DENSE_I8_TC_K512` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DENSE_I8_TC_L2ACT` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DENSE_I8_TC_Q8_ONLY` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DENSE_MMQ` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [AMD_HIP.md](AMD_HIP.md), [DETAILS.md](../docs/DETAILS.md), [prefill-ab.md](../docs/bench-results/2026-10-05-community-gfx1151/prefill-ab.md) |
| `STRATA_DENSE_PFGEMM` | 开 / 关 | AMD | - |
| `STRATA_DENSE_XMX` | 开 / 关 | Intel Arc | - |
| `STRATA_DEQUANT_SIDE` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_DETERMINISTIC` | 开 / 关 | NVIDIA 与 AMD | [DETERMINISTIC.md](DETERMINISTIC.md) |
| `STRATA_DF2_ATTN_SPLIT` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DF2_BATCH_AUTO` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DF2_FORK_2ND` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DF2_GEMM_TC` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DF2_HEAD_TC_V2` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DF2_KV_FUSE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DF2_MAX_ACTIVE_SLOTS` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_DF2_NPREFIX4` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DF2_OVERLAP_CTX` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DF2_SHORTLIST` | 开 / 关 | NVIDIA 与 AMD、Mac | - |
| `STRATA_DF2_SHORTLIST_BASE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DF2_SM120_GEMM` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DF2_WIDE_COMMIT_GRAPH` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DFLY_CONF_THRESH` | 数字 | Mac | - |
| `STRATA_DFLY_NO_ADAPTIVE` | 数字 | Mac | - |
| `STRATA_DFLY_PLATT_TRIM` | 数字 | Mac | - |
| `STRATA_DISJOINT_ADAPT` | 数字 | NVIDIA 与 AMD、Intel Arc | [DISJOINT_EXPERT_CACHE.md](../docs/DISJOINT_EXPERT_CACHE.md), [README.md](../docs/bench-results/2026-10-09-community-rtx-5080-4060ti-0.1.41/README.md) |
| `STRATA_DMA_BATCH` | 数字 | NVIDIA 与 AMD、Intel Arc | [BATCHED_DMA.md](../docs/BATCHED_DMA.md), [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_DOORBELL_PLAIN` | 开 / 关 | Intel Arc | - |
| `STRATA_DOWN_WS` | 开 / 关 | NVIDIA 与 AMD | [OLDER_GPUS.md](OLDER_GPUS.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_DRAFT_COPY_JSON_V2` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DS4_A_MB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_CPU_LANE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DS4_DISK_SKIP_AUTO` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_DISK_SKIP_BUDGET` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_DISK_SKIP_FROM` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_DISK_SKIP_SETTLE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_DISK_SKIP_W` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_DISK_SKIP_WINDOW` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_DSPARK_CUM` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_HIPK` | 数字 | AMD | - |
| `STRATA_DS4_LANE_FREE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_MARKS_INSIDE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_METAL_CTX` | 开 / 关 | Mac | - |
| `STRATA_DS4_NO_LIGHT` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DS4_NO_TC` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DS4_PIN_BY_NEED` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DS4_PIN_GB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_PREFIX_GB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_PREFIX_KEEP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_PREFIX_MIN` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_PREFIX_STOP` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_DS4_PROMPT_SKIP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_RAM_SKIP_W` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_RAM_TIER` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_READ_PIECE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_READ_PIECES` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_READ_ROUNDS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_RESTORE_POINTS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_RESTORE_TAIL_AUTO` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_REUSE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_SLOT_CAP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_SLOT_DAYS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_SLOT_DIR` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_DS4_SLOT_GB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_SLOT_KEEP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_SLOT_MIN` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_STREAM` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_DS4_SYCL_SPILLS_ALL` | 开 / 关 | Intel Arc | - |
| `STRATA_DS4_THP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_DS4_X16` | 开 / 关 | AMD | - |
| `STRATA_DUMP_FIRST_LOGITS` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [DGX_SPARK_LINUX.md](DGX_SPARK_LINUX.md) |
| `STRATA_DUMP_MOE_INPUT` | 文本 | NVIDIA 与 AMD | [NVFP4.md](NVFP4.md) |
| `STRATA_EMBED_VRAM` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_EP_MIRROR` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_EP_PREFILL_PUSH` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_EP_PREFILL_REDUCE` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_EVICT_VRAM_PAGE_CACHE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_EXACT` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_EXCHANGE_ROTATE` | 开 / 关 | NVIDIA 与 AMD、Intel Arc、CPU | [DETAILS.md](../docs/DETAILS.md), [EXCHANGE_ROTATION.md](../docs/EXCHANGE_ROTATION.md), [README.md](../docs/bench-results/2026-10-06-community-2x-rx-7900-gre/README.md) |
| `STRATA_EXPDEC_MINB` | 数字 | NVIDIA 与 AMD | [EXPERTDEC.md](EXPERTDEC.md) |
| `STRATA_EXPDEC_MINBLK` | 数字 | NVIDIA 与 AMD | [EXPERTDEC.md](EXPERTDEC.md) |
| `STRATA_EXPDEC_RB` | 数字 | NVIDIA 与 AMD | [EXPERTDEC.md](EXPERTDEC.md) |
| `STRATA_EXPERT_CACHE_BANKED` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_EXPERT_I8_KQUANTS` | 文本 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_EXPERT_NIBBLE` | 开 / 关 | NVIDIA 与 AMD | [OLDER_GPUS.md](OLDER_GPUS.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_EXPERT_NIBBLE_FMTS` | 开 / 关 | NVIDIA 与 AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_EXPERT_NIBBLE_RECHECK` | 开 / 关 | NVIDIA 与 AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_EXPERT_NIBBLE_SKIP` | 开 / 关 | NVIDIA 与 AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_EXPERT_PROFILE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_EXPERT_V2K` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [QUANTS.md](QUANTS.md), [QWEN36.md](QWEN36.md) |
| `STRATA_EXP_MODE` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [AMD_HIP.md](AMD_HIP.md), [OLDER_GPUS.md](OLDER_GPUS.md), [QWEN4_35B.md](QWEN4_35B.md) |
| `STRATA_F16_RANGE` | 开 / 关 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md), [README.md](../docs/bench-results/2026-10-04-rdna2-fp16-prompt/README.md), [README.md](../docs/bench-results/2026-10-09-community-2x-rx-6900xt-0.1.41/README.md) |
| `STRATA_FETCH_THREADS` | 数字 | NVIDIA 与 AMD、Intel Arc | [UNSLOTH_Q4.md](UNSLOTH_Q4.md) |
| `STRATA_FILE_CACHE_MIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_FILE_CACHE_OLD_RULE` | 开 / 关 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_FILE_RELEASE` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-10-04-windows-mapped-release/README.md) |
| `STRATA_FILL_AHEAD` | 数字 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_FLAGB_MEMOP` | 开 / 关 | NVIDIA | - |
| `STRATA_FS_SLOTS` | 开 / 关 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md), [DETAILS.md](../docs/DETAILS.md), [DETERMINISM.md](DETERMINISM.md) |
| `STRATA_GB10_GR_DOWN_W1` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_GDN_CHUNK` | 数字 | NVIDIA 与 AMD | [GDN_CONTRACT.md](../docs/GDN_CONTRACT.md), [NVIDIA_V100.md](NVIDIA_V100.md), [RESULTS.md](../docs/bench-results/2026-10-02-gdn-chunk/RESULTS.md) |
| `STRATA_GDN_DEFERRED` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_GDN_DOUBLE_CONV_PREP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_GDN_FUSE_QK` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_GDN_GSB512_PIPE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_GDN_NORM_WARP` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_GDN_PIPELINE` | 数字 | NVIDIA 与 AMD、Intel Arc | [GDN_CONTRACT.md](../docs/GDN_CONTRACT.md) |
| `STRATA_GDN_PIPE_T8` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_GDN_REC_HEADS` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_GDN_TC75` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_GDN_TC_ANY_SMS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_GDN_TC_TILES4` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_GDN_W64_PIPE` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_GFX1030_EXP8` | 文本 | AMD | - |
| `STRATA_GFX103_FAST_DEFAULTS` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_GFX11_CHUNK` | 开 / 关 | AMD | - |
| `STRATA_GFX12_CHUNK` | 文本 | AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_GFX12_RING` | 开 / 关 | AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_GFX906_ATTN_QUERY_SWIZZLE` | 开 / 关 | AMD | [AMD_HIP.md](AMD_HIP.md), [README.md](../docs/bench-results/2026-10-08-gfx906-qsa-query-swizzle/README.md) |
| `STRATA_GFX906_ATTN_REDUCE12` | 开 / 关 | AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_GFX906_HC_DEC` | 开 / 关 | AMD | - |
| `STRATA_GFX906_HC_F16` | 开 / 关 | AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_GFX906_HC_F32` | 开 / 关 | AMD | - |
| `STRATA_GFX906_HC_INJECT` | 开 / 关 | AMD | - |
| `STRATA_GFX906_QSA_PA` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_GFX906_QSA_PA_MIN_NQ` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_GLIMMER_CPU_FFN_PREFILL` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_GLIMMER_GB10_W2_MASK` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_GLIMMER_HOP16` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_GLIMMER_KV_HEADMAJOR` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_GLIMMER_NO_W2_KV5` | 开 / 关 | Intel Arc | - |
| `STRATA_GLIMMER_NO_W2_NORM` | 开 / 关 | Intel Arc | - |
| `STRATA_GLIMMER_NO_W2_PREFILL` | 开 / 关 | Intel Arc | - |
| `STRATA_GLIMMER_PA_RDNA2` | 开 / 关 | AMD | - |
| `STRATA_GLIMMER_SLOT_CACHE_MIB` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_GLIMMER_TP` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_GLIMMER_TP_ALLREDUCE` | 数字 | NVIDIA | - |
| `STRATA_GLIMMER_TP_PROTO` | 开 / 关 | NVIDIA | - |
| `STRATA_GLIMMER_TP_TRANSPORT` | 开 / 关 | NVIDIA | - |
| `STRATA_GLIMMER_W3_MASK` | 数字 | Intel Arc | - |
| `STRATA_GLM_EXL3_DECODE` | 开 / 关 | NVIDIA | - |
| `STRATA_GREEN_PREFILL_MIN_TOKENS` | 数字 | NVIDIA | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_GREEN_PREFILL_SMS` | 数字 | NVIDIA | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_GRID_PAD` | 开 / 关 | AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_GR_DOWN_NOSPILL` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_GR_DOWN_TG` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [DGX_SPARK_LINUX.md](DGX_SPARK_LINUX.md) |
| `STRATA_GR_FUSED` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [INTEL.md](INTEL.md), [README.md](../docs/bench-results/2026-12-05-community-rx-9070-xt-linux-hip/README.md) |
| `STRATA_GR_LOADS` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_GR_Q8_DOWN_MODE` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_GR_Q8_UP_COLS` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_GR_Q8_UP_MODE` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_GR_RDNA` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_GR_RDNA_Q8_MODE` | 数字 | NVIDIA 与 AMD | [README.md](../docs/bench-results/2026-12-06-community-rx-6900-xt-qwen4-35b-a3b-q6k-384k/README.md) |
| `STRATA_GR_SPLIT` | 开 / 关 | AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_GR_V70` | 数字 | NVIDIA 与 AMD | [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_HALO_Q4` | 开 / 关 | NVIDIA 与 AMD | [QWEN4_35B.md](QWEN4_35B.md) |
| `STRATA_HALO_Q4_EXACT` | 开 / 关 | NVIDIA 与 AMD | [QWEN4_35B.md](QWEN4_35B.md) |
| `STRATA_HALO_Q4_INJECT_EXACT` | 开 / 关 | NVIDIA 与 AMD | [QWEN4_35B.md](QWEN4_35B.md) |
| `STRATA_HALO_Q4_PA_FAST` | 开 / 关 | AMD | - |
| `STRATA_HALO_Q4_SCORES_MIN` | 数字 | AMD | - |
| `STRATA_HALO_Q4_SELECT_WMMA` | 文本 | AMD | - |
| `STRATA_HALO_SF4_TRUNK` | 文本 | AMD | - |
| `STRATA_HANDOFF_PIPE` | 数字 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_HC_BF16TC_FUSE_RED` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_HC_BF16TC_NG4` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HC_BF16TC_PDL` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_HC_BF16TC_SM120` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HC_PERSIST` | 数字 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md), [README.md](../docs/bench-results/README.md), [README.md](../docs/bench-results/2026-10-12-hc-persist-gfx1030/README.md) |
| `STRATA_HC_Q8_BF16TC` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HC_Q8_FAST` | 文本 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_HC_Q8_Q4` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_HC_Q8_REQUANT` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_HC_Q8_TC` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HC_Q8_UP_FAST` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HC_REQ8` | 开 / 关 | NVIDIA 与 AMD、Mac | [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-12-16-rdna23-rx-6900-xt/README.md) |
| `STRATA_HC_SOA128` | 文本 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_HC_SOA128_SM75` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_HEAD_HOST` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_HEAD_WIDE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HEAD_WIDE2` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_HGEMM_CHECK` | 数字 | NVIDIA | - |
| `STRATA_HGEMM_SM60` | 数字 | NVIDIA | - |
| `STRATA_HIPBLASLT_MOE_MIN_B` | 数字 | AMD | - |
| `STRATA_HIPBLASLT_TUNING` | 开 / 关 | AMD、Intel Arc | [AMD_HIP.md](AMD_HIP.md), [AMD_HIP_PERFORMANCE.md](AMD_HIP_PERFORMANCE.md), [RADEON_780M.md](RADEON_780M.md) |
| `STRATA_HIPBLASLT_VERBOSE` | 文本 | AMD、Intel Arc | [AMD_HIP.md](AMD_HIP.md), [METHOD-AND-DISCLOSURES.md](../docs/bench-results/2026-10-03-community-r9700-windows/METHOD-AND-DISCLOSURES.md), [README.md](../docs/bench-results/2026-10-03-community-r9700-windows/README.md) |
| `STRATA_HIP_ADAPT_KERNEL_COPY` | 开 / 关 | AMD、Intel Arc | [AMD_HIP.md](AMD_HIP.md), [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-10-07-rdna2-qsa-select-simt/README.md) |
| `STRATA_HIP_DYNAMIC_QUEUES` | 开 / 关 | NVIDIA 与 AMD | [README.md](../docs/bench-results/2026-12-16-rdna23-rx-6900-xt/README.md) |
| `STRATA_HIP_EXP8_EXPDEC_DOWN` | 开 / 关 | NVIDIA 与 AMD | [EXPERTDEC.md](EXPERTDEC.md) |
| `STRATA_HIP_EXP_STRIDED8` | 开 / 关 | NVIDIA 与 AMD | [EXPERTDEC.md](EXPERTDEC.md) |
| `STRATA_HIP_KV_FP8_SMALL` | 开 / 关 | AMD | [INKLING_KV.md](INKLING_KV.md) |
| `STRATA_HIP_MMVQ_IL` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HIP_RDNA2_MOE` | 开 / 关 | AMD | - |
| `STRATA_HIP_ROUTER_OLD` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_HIP_TTM_CAP` | 开 / 关 | AMD | - |
| `STRATA_HIP_WMMA_MIN_Q` | 数字 | AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_HOST_CORE` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_HOST_UNCACHED` | 开 / 关 | Intel Arc | - |
| `STRATA_HY4_ENGRAM_FAULT_ONCE` | 数字 | Mac | - |
| `STRATA_HY4_FLASH_3STREAM_DMA` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_ADA_FP8_DENSE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_ADA_FP8_F16ACC` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_ATTN_FUSE_DECODE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_BF16_LM_STATE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_BF16_R4` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_C10_TIER0_ZD` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_COPY_WINDOW_MAX` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_CPU_CHECK_FINITE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_CPU_DOWN_MULT` | 数字 | CPU | - |
| `STRATA_HY4_FLASH_CPU_GU_MULT` | 数字 | CPU | - |
| `STRATA_HY4_FLASH_CPU_MERGED_PHASE` | 数字 | CPU | - |
| `STRATA_HY4_FLASH_CPU_PCIE_GUARD` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_CPU_PREFER_UNPINNED` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_DENSE_BF16` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_DENSE_Q8` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_DENSE_Q8_PACKED` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_DENSE_W8A8` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_DFLY_DRAFT_GRAPH` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_DFLY_FUSE_LC` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_DFLY_SHORTLIST` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_DFLY_SHORTLIST_MARGIN` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_DFLY_SLIM` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_DIRECT_SWAP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_EAGER_INIT` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_ELASTIC` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_ENGRAM_CACHE_ROWS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_ENGRAM_IO_THREADS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_ENTROPY_QUOTA` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_EXACT_REPLY` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_FORCE_WARM` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_FUSED_CPU_GU` | 数字 | CPU | - |
| `STRATA_HY4_FLASH_FUSED_GU_SWIGLU` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_FUSED_LAUNCH` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_FUSED_MOE_DM16` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_FUSED_MOE_LEGACY_V2` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_FUSED_MOE_V2` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_FUSED_NORM_QUANT` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_GPU_GREEDY_VERIFY` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_GRAPHS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_HC_TRANSITION_V2` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_HOST_PIN_EMBD` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_IDX_BF16_TC` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_IDX_FAST` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_IDX_HMMA_LEGACY` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_IDX_TC` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_KV_SSD_SPILL` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_L2_PERSIST_MIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_L2_PERSIST_WINDOW` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_LAYER_F16_CACHE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_LM8K_PIPE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_MOE_BACKEND` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_MTP_Q8` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_OUTPUT_Q8_TIGHT` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_OWN_PDL` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PB_Q8_TC` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PDL` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_ASYNC_SYNC` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_ATTN_TP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_COMPUTE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_DENSE_TP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_GRAPHS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_LM_TP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_MAX_LAYERS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_MAX_PROMOTE_PER_TOK` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_OVERLAP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_PROMOTE_HITS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_RESERVE_MIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_SHEXP_TP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_STREAM_MOE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_TIER` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_TOKEN_GRAPH` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_VRAM_GIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PEER_WORKER_VRAM_GIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PGEMM_BUCKET` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PHASES` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PIN_ANON_SHADOW` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PIN_THP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PIN_THREADS` | 数字 | CPU | - |
| `STRATA_HY4_FLASH_PIN_TIMEOUT_MS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PREFETCH_COLD` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PREFILL_BORROW_MIN_TOKENS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PREFILL_LM_ASYNC` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PREFILL_PREWARM` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PREFILL_SUPER_MOE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_PRE_READY_EXPERT_WARM` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_REMOTE_PEER` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_REMOTE_PEER_MAX_RTT_MS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SELECTIVE_DENSE_PP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SESSION_DEBOUNCE_MS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SESSION_DIR` | 开 / 关 | NVIDIA 与 AMD、Intel Arc、Mac | - |
| `STRATA_HY4_FLASH_SESSION_MIN_TOKENS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SKIP_IDLE_MISS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SKIP_WARMUP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SLAB_TIERPOOL_V2` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SM120` | 开 / 关 | NVIDIA | - |
| `STRATA_HY4_FLASH_SM120_ALLREDUCE` | 开 / 关 | NVIDIA | - |
| `STRATA_HY4_FLASH_SM120_DENSE` | 开 / 关 | NVIDIA | - |
| `STRATA_HY4_FLASH_SM120_KV_Q8` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SM120_MIN_ELEMS` | 数字 | NVIDIA | - |
| `STRATA_HY4_FLASH_SM120_MOE` | 开 / 关 | NVIDIA | - |
| `STRATA_HY4_FLASH_SM120_MOE_GU` | 开 / 关 | NVIDIA | - |
| `STRATA_HY4_FLASH_SM120_OVERLAP` | 开 / 关 | NVIDIA | - |
| `STRATA_HY4_FLASH_SM120_PDL` | 数字 | NVIDIA | - |
| `STRATA_HY4_FLASH_SM120_PREFILL` | 开 / 关 | NVIDIA | - |
| `STRATA_HY4_FLASH_SM120_Q8` | 开 / 关 | NVIDIA | - |
| `STRATA_HY4_FLASH_SM120_Q8_F32` | 开 / 关 | NVIDIA | - |
| `STRATA_HY4_FLASH_SM120_ROUTER` | 开 / 关 | NVIDIA | - |
| `STRATA_HY4_FLASH_SM120_V3_XL` | 数字 | NVIDIA | - |
| `STRATA_HY4_FLASH_SM120_WS_MOE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SM86_MOE_V2` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SMEM_IQ` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SORT_SAMPLE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SSD_DIRECT` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SSD_GBPS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SSD_MIRROR` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SSD_RAM_GIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SSD_STORE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SSD_THREADS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SSD_UNMAP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SSD_URING` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SUFFIX_DRAFT` | 数字 | NVIDIA 与 AMD、Mac | - |
| `STRATA_HY4_FLASH_SUFFIX_SAM` | 数字 | Intel Arc | - |
| `STRATA_HY4_FLASH_SUPER_MOE_CPU_TAIL` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SUPER_MOE_MIXED` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_SWA_RING` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_T1_PLANNER` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_T1_VERIFY` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_UNABSORBED_SWA` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_UNIFIED_STARTUP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_VERIFY_DEDUP_V2` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_VERIFY_PER_QUERY` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_VHEAD_BITPLANE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_VISION_CPU_MAX_PIXELS` | 数字 | CPU | - |
| `STRATA_HY4_FLASH_WHOLE_ROW_MLA` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_WIDE_VERIFY_W32` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_WINDOW_DEVICE_PLAN` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_WINDOW_PARALLEL_PIPELINE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_FLASH_WIN_PIN_MAX_GIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_PEER_XMX` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_HY4_RAM_GB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_TAIL_SKIP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_HY4_VRAM_GB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_I8_DBG` | 数字 | Intel Arc | [INTEL_INT8_EXPERTS.md](INTEL_INT8_EXPERTS.md) |
| `STRATA_I8_DEFER` | 开 / 关 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_I8_GRF` | 数字 | Intel Arc | [INTEL_INT8_EXPERTS.md](INTEL_INT8_EXPERTS.md) |
| `STRATA_I8_MT` | 数字 | Intel Arc | [INTEL_INT8_EXPERTS.md](INTEL_INT8_EXPERTS.md) |
| `STRATA_I8_PASCAL_GRID` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_I8_WG` | 数字 | Intel Arc | [INTEL_INT8_EXPERTS.md](INTEL_INT8_EXPERTS.md) |
| `STRATA_INK_5060TI_MACRO_BF16` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_INK_5090_DRAFTPOL_EXACT` | 数字 | NVIDIA | - |
| `STRATA_INK_ATTN_PROBE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_ATTN_PROBE_DUMP` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_ATTN_PROBE_DUMP_VISIT` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_ATTN_PROBE_EVERY` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_ATTN_PROBE_MAXREC` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_ATTN_PROBE_MINCTX` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_ATTN_PROBE_NEEDLE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_B70_KERNELS` | 文本 | Intel Arc | - |
| `STRATA_INK_B70_TURBO` | 文本 | NVIDIA 与 AMD、Intel Arc | - |
| `STRATA_INK_DF2_RING_PLAN` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_DFLASH2_FORCE` | 开 / 关 | NVIDIA 与 AMD | [MODELS.md](MODELS.md) |
| `STRATA_INK_DYNAMIC_PINNED_MIB` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_INK_ELASTIC_1M` | 文本 | NVIDIA 与 AMD | [INKLING_SM120.md](INKLING_SM120.md) |
| `STRATA_INK_ELASTIC_COMPACT_MAX_CTX` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_ELASTIC_DRAFT_HOST_PCT` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_ELASTIC_HEAT` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_ELASTIC_HOST_GIB` | 数字 | AMD | - |
| `STRATA_INK_FAST_KERNELS` | 开 / 关 | AMD Radeon AI PRO R9700 (HIP) | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_INK_GFX11_CHUNK` | 数字 | AMD | - |
| `STRATA_INK_GGUF_DP4A` | 开 / 关 | Intel Arc | - |
| `STRATA_INK_INTELARC` | 文本 | Intel Arc | [INTEL_ARC.md](INTEL_ARC.md) |
| `STRATA_INK_INTELARC_BF16_SCONV` | 开 / 关 | Intel Arc | - |
| `STRATA_INK_INTELARC_BMG_FAST` | 文本 | Intel Arc | - |
| `STRATA_INK_INTELARC_EXACT` | 文本 | Intel Arc | - |
| `STRATA_INK_INTELARC_FP8_KV` | 文本 | Intel Arc | - |
| `STRATA_INK_KV_FIRST` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_KV_FLOOR_MIB` | 数字 | AMD | - |
| `STRATA_INK_KV_K8V4` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_KV_PREALLOC` | 开 / 关 | NVIDIA 与 AMD | [INKLING_KV.md](INKLING_KV.md) |
| `STRATA_INK_KV_RAM_MB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_KV_SSD_DIR` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_M1_DNPF` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_M5MAX` | 开 / 关 | Mac | - |
| `STRATA_INK_M5MAX_EXACT` | 开 / 关 | Mac | - |
| `STRATA_INK_MAX_PREFILL_CHUNK` | 数字 | AMD | - |
| `STRATA_INK_NUMA` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_PREFILL_CAP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_R9700` | 文本 | AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_INK_R9700_ASYNC_CKPT` | 文本 | AMD | - |
| `STRATA_INK_R9700_BSPEC_K` | 文本 | AMD | - |
| `STRATA_INK_R9700_CAND` | 开 / 关 | AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_INK_R9700_CHUNK` | 开 / 关 | AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_INK_R9700_CODA_SF4` | 文本 | AMD | - |
| `STRATA_INK_R9700_DF2_FAST` | 文本 | AMD | - |
| `STRATA_INK_R9700_EXACT` | 文本 | AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_INK_R9700_EXACT_CHUNK` | 开 / 关 | AMD | - |
| `STRATA_INK_R9700_FIXED_SWA` | 文本 | AMD | - |
| `STRATA_INK_R9700_FP8_BLASLT` | 数字 | AMD | - |
| `STRATA_INK_R9700_FP8_DECODE` | 文本 | AMD | - |
| `STRATA_INK_R9700_FP8_MOE` | 文本 | AMD | - |
| `STRATA_INK_R9700_FP8_TAIL` | 数字 | AMD | - |
| `STRATA_INK_R9700_FP8_TAPS` | 开 / 关 | AMD | - |
| `STRATA_INK_R9700_FP8_TRUNK` | 文本 | AMD | - |
| `STRATA_INK_R9700_FUSED_ATTN` | 文本 | AMD | - |
| `STRATA_INK_R9700_GQA4` | 文本 | AMD | - |
| `STRATA_INK_R9700_GRAPH_WARM` | 开 / 关 | AMD | - |
| `STRATA_INK_R9700_INT4_SCREEN` | 数字 | AMD | - |
| `STRATA_INK_R9700_KCOAL_MOE` | 文本 | AMD | - |
| `STRATA_INK_R9700_NT_MALL` | 文本 | AMD | - |
| `STRATA_INK_R9700_PREWARM` | 文本 | AMD | - |
| `STRATA_INK_R9700_Q4_SCREEN` | 文本 | AMD | - |
| `STRATA_INK_R9700_Q8_TRUNK` | 文本 | AMD | - |
| `STRATA_INK_R9700_SPEC` | 文本 | AMD | - |
| `STRATA_INK_R9700_TGRAPH_WARM` | 开 / 关 | AMD | - |
| `STRATA_INK_R9700_TREE_FP8_MOE` | 文本 | AMD | - |
| `STRATA_INK_RAM_CAP_MB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_SLOT_CACHE_MIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_SM120_BEAM` | 数字 | NVIDIA | - |
| `STRATA_INK_SM120_BSPEC_KD` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_SM120_C64_DRAFT_K` | 数字 | NVIDIA | - |
| `STRATA_INK_SM120_C64_TAIL_MODE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_SM120_CHAIN2` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_SM120_CHAIN2_THR` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_SM120_CHUNK` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_SM120_EXACT` | 文本 | NVIDIA | [INKLING_SM120.md](INKLING_SM120.md) |
| `STRATA_INK_SM120_M1_TC` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_SM120_MACRO_BF16` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_INK_SM120_MAX_NODES` | 数字 | NVIDIA | - |
| `STRATA_INK_SM120_MOE_FORCE` | 开 / 关 | NVIDIA | [INKLING_SM120.md](INKLING_SM120.md) |
| `STRATA_INK_SM120_MX8_TO_SF4` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_SM120_PCIE_SHARE` | 文本 | NVIDIA | - |
| `STRATA_INK_SM120_PF_MX8` | 数字 | NVIDIA | - |
| `STRATA_INK_SM120_PLD` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_SM120_PLD_MAX_M` | 数字 | NVIDIA | - |
| `STRATA_INK_SM120_SF4_TRUNK` | 数字 | NVIDIA | - |
| `STRATA_INK_SM120_SPEC_COST` | 文本 | NVIDIA | - |
| `STRATA_INK_SM120_SPEC_PLAIN` | 文本 | NVIDIA | - |
| `STRATA_INK_STRIXHALO` | 开 / 关 | AMD | - |
| `STRATA_INK_STRIXHALO_ASYNC_CKPT` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_C64` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_C64_K` | 数字 | AMD | - |
| `STRATA_INK_STRIXHALO_C64_SPEC` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_CHUNK` | 数字 | AMD | - |
| `STRATA_INK_STRIXHALO_EXACT` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_FLUSH` | 数字 | AMD | - |
| `STRATA_INK_STRIXHALO_FP8_KV_C64` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_NT` | 开 / 关 | AMD | - |
| `STRATA_INK_STRIXHALO_PASS0_PRUNE` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_PASS0_SURVIVE` | 数字 | AMD | - |
| `STRATA_INK_STRIXHALO_PF_I8` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_PF_IU4` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_PLD` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_SAMPLED_TREE` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_SCREEN_U4` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_SF4_TAPS` | 开 / 关 | AMD | - |
| `STRATA_INK_STRIXHALO_SLAB` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_SWA_FUSED` | 开 / 关 | AMD | - |
| `STRATA_INK_STRIXHALO_TREE16` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_TRI_ENGINE` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_TRUNK_Q8` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_TURBO` | 文本 | AMD | - |
| `STRATA_INK_STRIXHALO_ZEN5` | 文本 | AMD | - |
| `STRATA_INK_TAIL_SKIP` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [INKLING_TURBO.md](INKLING_TURBO.md), [INTEL_ARC.md](INTEL_ARC.md) |
| `STRATA_INK_TC_ATTN_DEPTH` | 开 / 关 | NVIDIA 与 AMD | [INKLING_SM120.md](INKLING_SM120.md) |
| `STRATA_INK_TC_ATTN_KV8` | 开 / 关 | NVIDIA 与 AMD | [INKLING_SM120.md](INKLING_SM120.md) |
| `STRATA_INK_TC_ATTN_NBUF` | 开 / 关 | NVIDIA 与 AMD | [INKLING_SM120.md](INKLING_SM120.md) |
| `STRATA_INK_TC_ATTN_SPLITS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INK_TOPUP_MAXB` | 数字 | AMD | - |
| `STRATA_INK_TOPUP_MOE` | 数字 | AMD | - |
| `STRATA_INK_VERIFY_SHARED_KV` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_INK_VERIFY_SHARED_ROWS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_INTEL_GEN` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_IO_PF_AHEAD` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_IO_PF_GATE` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [release-notes-0.2.0.md](../docs/release-notes-0.2.0.md) |
| `STRATA_IO_PF_GATE_LO` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_IO_PF_GATE_USEFUL` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_IO_PF_STAGE` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-10-08-community-rtx4090-iq3xxs-200k-code/README.md), [README.md](../docs/bench-results/2026-10-08-community-rtx4090-iq3xxs-200k-ru/README.md) |
| `STRATA_IO_PF_THREADS` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_IO_PREFETCH` | 开 / 关 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md), [DETAILS.md](../docs/DETAILS.md), [RADEON_780M.md](RADEON_780M.md) |
| `STRATA_IO_PREFETCH_DEPTH` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_IQ3S_GATHER` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_IQ3S_MT1` | 开 / 关 | CPU | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_IQ3S_WIDE` | 数字 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_IQ3_SH9` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_IQ512_DOWN` | 数字 | CPU | - |
| `STRATA_IQ512_DOWN_MIN` | 数字 | CPU | - |
| `STRATA_IQ512_FUSED_MAX` | 数字 | CPU | - |
| `STRATA_IQ_DECODE_FAST` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_IQ_DECODE_FAST_FMTS` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_IQ_NVFP4_FAST_UNPACK` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_IQ_NVFP4_FUSED_GUD` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_IQ_STAGE_GRID` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [GYRO.md](GYRO.md), [release-notes-0.2.2.md](../docs/release-notes-0.2.2.md), [README.md](../docs/bench-results/2026-10-04-community-rx-6800-windows/README.md) |
| `STRATA_IQ_STAGE_TABLES` | 开 / 关 | NVIDIA 与 AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_IQ_SUB64` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KEEP_RESIDENT_ARENA` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQ256_ZEN3` | 开 / 关 | CPU | - |
| `STRATA_KQP_AMD_BATCH` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_AMD_DEC` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_AMD_HEAD` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_AMD_PF` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_AMD_PF_MODE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KQP_AMD_SAMPLER` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_AMD_WIN_CAP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_KQP_AMD_WMMA_DENSE` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_AMD_WMMA_MOE` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_AMD_WMMA_MOE_MIN` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_KQP_B70_BATCH_SFX` | 数字 | Intel Arc | - |
| `STRATA_KQP_B70_BURST_ADMIT` | 开 / 关 | Intel Arc | - |
| `STRATA_KQP_B70_COREAD` | 数字 | Intel Arc | - |
| `STRATA_KQP_B70_EXACT` | 开 / 关 | Intel Arc | - |
| `STRATA_KQP_B70_XMX_DENSE` | 数字 | Intel Arc | - |
| `STRATA_KQP_B70_XMX_MOE` | 数字 | Intel Arc | - |
| `STRATA_KQP_B70_XMX_MOE_MIN_G` | 数字 | Intel Arc | - |
| `STRATA_KQP_BUCKET_GRAPH` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KQP_COALESCE_BGEN` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KQP_COALESCE_MAX_TOKS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_KQP_CUDA_EXACT` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_CUDA_FAST` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_METAL_EXACT` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KQP_METAL_HPREP` | 开 / 关 | Mac | - |
| `STRATA_KQP_MTP_RING` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KQP_PARALLEL_DF2_LEASE` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_PARALLEL_EXACT` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_PARALLEL_FAST` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_PARALLEL_GDN_R2` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_PARALLEL_KV` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KQP_PARALLEL_MOE` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_PARALLEL_MOE_TC_MIN` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KQP_R9700` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_R9700_EXACT` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KQP_SPEC_BATCH` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KQP_SPILL` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_SPILL_EXACT` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KQP_SPILL_PROFILE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KQP_STRIX` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_KQP_STRIX_EXACT` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KVA` | 开 / 关 | NVIDIA 与 AMD | [KVA.md](KVA.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md), [README.md](../docs/bench-results/2026-12-24-community-titan-rtx-nemochonk-nano-95b-a7b-ultra/README.md) |
| `STRATA_KVA_ANY_MODEL` | 开 / 关 | NVIDIA 与 AMD | [KVA.md](KVA.md) |
| `STRATA_KVA_CAPTURE` | 开 / 关 | NVIDIA 与 AMD | [KVA.md](KVA.md) |
| `STRATA_KVA_CAPTURE_FP32` | 开 / 关 | NVIDIA 与 AMD | [KVA.md](KVA.md) |
| `STRATA_KVA_GDN_NORM` | 数字 | NVIDIA 与 AMD | [KVA.md](KVA.md) |
| `STRATA_KVA_MIN_PROMPT` | 数字 | NVIDIA 与 AMD | [KVA.md](KVA.md) |
| `STRATA_KVA_MODE` | 开 / 关 | NVIDIA 与 AMD | [KVA.md](KVA.md) |
| `STRATA_KVA_ONLY` | 开 / 关 | NVIDIA 与 AMD | [KVA.md](KVA.md) |
| `STRATA_KVA_ORACLE` | 开 / 关 | NVIDIA 与 AMD | [KVA.md](KVA.md) |
| `STRATA_KVA_SKIP` | 开 / 关 | NVIDIA 与 AMD | [KVA.md](KVA.md) |
| `STRATA_KVA_SUFFIX` | 数字 | NVIDIA 与 AMD | [KVA.md](KVA.md) |
| `STRATA_KV_GROW` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_KV_GROW_HOLD` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_KV_HOST_LAZY` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KV_HOST_REGISTER` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_KV_HOST_SHRINK` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KV_PREFETCH` | 数字 | NVIDIA 与 AMD、Intel Arc | [KV_PREFETCH.md](../docs/KV_PREFETCH.md), [README.md](../docs/bench-results/README.md), [README.md](../docs/bench-results/2026-10-06-community-rtx4090-opt-ins/README.md) |
| `STRATA_KV_ROT` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md), [SPLIT_SERVE.md](SPLIT_SERVE.md) |
| `STRATA_KV_SPILL_DIR` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_KV_STREAM_FAST` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_L32_KDA_SEQ` | 数字 | Intel Arc | - |
| `STRATA_L32_MTP_ONLINE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_L32_SEGMENTED` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_L32_SKIP_TAU` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_L3_PF` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-12-06-community-rx-6900-xt-qwen4-35b-a3b-q6k-384k/README.md) |
| `STRATA_L3_PF_TOP` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_LAUNCH_CPUS` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_LAUNCH_PERSIST` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_LAUNCH_SPIN_US` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_LAUNCH_YIELD` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_LEND_MIRROR` | 文本 | Intel Arc | [INTEL.md](INTEL.md), [INTEL_ARC.md](INTEL_ARC.md) |
| `STRATA_LINUX_GFX12_RESERVE_MIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_LM_HIP` | 开 / 关 | AMD | - |
| `STRATA_LM_KV_SKIP` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_LOGITS_DUMP` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [DETERMINISTIC.md](DETERMINISTIC.md), [KVA.md](KVA.md) |
| `STRATA_LOGPOS_TOPK` | 数字 | NVIDIA 与 AMD、Intel Arc | [QUANTS.md](QUANTS.md), [UNSLOTH_Q4.md](UNSLOTH_Q4.md), [README.md](../docs/bench-results/2026-10-03-v100-prompt-attn/README.md) |
| `STRATA_MEGAKERNEL` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_MEMORY_LIMIT_MIB` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_METAL_ARCHIVE_DIR` | 开 / 关 | Mac | - |
| `STRATA_METAL_ARENA_ELASTIC` | 开 / 关 | Mac | - |
| `STRATA_METAL_ARENA_GB` | 数字 | Mac | [MAC.md](MAC.md), [README_MAC-Metal.md](../docs/hy4-flash/README_MAC-Metal.md) |
| `STRATA_METAL_CONTIG` | 数字 | Mac | [MAC.md](MAC.md) |
| `STRATA_METAL_DENSE_Q8` | 数字 | Mac | - |
| `STRATA_METAL_DF2_CHAIN_SURV` | 数字 | Mac | - |
| `STRATA_METAL_ENGRAM_PREFETCH` | 数字 | Mac | - |
| `STRATA_METAL_EXP_CACHE_GB` | 数字 | Mac | - |
| `STRATA_METAL_FORCE_TRACKED` | 数字 | Mac | - |
| `STRATA_METAL_GDN_REUSE` | 开 / 关 | Mac | [MAC.md](MAC.md) |
| `STRATA_METAL_GYRO_TILES` | 开 / 关 | Mac | [MAC.md](MAC.md) |
| `STRATA_METAL_KEEP_FREE_GB` | 数字 | Mac | [MAC.md](MAC.md) |
| `STRATA_METAL_KEEP_HOST_WEIGHTS` | 开 / 关 | Mac | [MAC.md](MAC.md) |
| `STRATA_METAL_KPROF` | 数字 | Mac | [MAC.md](MAC.md) |
| `STRATA_METAL_KV_ELASTIC` | 开 / 关 | Mac | - |
| `STRATA_METAL_LEAVE_SHARE` | 数字 | Mac | [MAC.md](MAC.md) |
| `STRATA_METAL_MOE16_STREAM` | 数字 | Mac | - |
| `STRATA_METAL_MTP_CHAIN` | 开 / 关 | Mac | [MAC.md](MAC.md) |
| `STRATA_METAL_MTP_SKIP` | 开 / 关 | Mac | [MAC.md](MAC.md) |
| `STRATA_METAL_NEIGHBOURS` | 数字 | Mac | - |
| `STRATA_METAL_NO_PREFAULT` | 数字 | Mac | - |
| `STRATA_METAL_PG_QMM` | 开 / 关 | Mac | - |
| `STRATA_METAL_PG_V6` | 开 / 关 | Mac | - |
| `STRATA_METAL_PRESSURE_RELEASE_GB` | 数字 | Mac | - |
| `STRATA_METAL_PROMPT` | 开 / 关 | Mac | [MAC.md](MAC.md) |
| `STRATA_METAL_PROMPT_CHUNK` | 数字 | Mac | [MAC.md](MAC.md) |
| `STRATA_METAL_PROMPT_EXPERTS` | 开 / 关 | Mac | [MAC.md](MAC.md) |
| `STRATA_METAL_RESIDENCY_SET` | 数字 | Mac | - |
| `STRATA_METAL_SEG_FILL` | 文本 | Mac | - |
| `STRATA_METAL_STREAM` | 开 / 关 | Mac | [MAC.md](MAC.md) |
| `STRATA_METAL_STRICT_FP` | 数字 | Mac | - |
| `STRATA_METAL_TOPK_SPLIT_MIN` | 数字 | Mac | - |
| `STRATA_METAL_TRACE` | 开 / 关 | Mac | [MAC.md](MAC.md) |
| `STRATA_METAL_VRAM_RESERVE_MIB` | 数字 | Mac | - |
| `STRATA_METAL_WIRE_ARENA` | 数字 | Mac | [MAC.md](MAC.md) |
| `STRATA_MIRROR_DROP_CACHE` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_MIRROR_MIB` | 数字 | Intel Arc | [INTEL.md](INTEL.md), [INTEL_ARC.md](INTEL_ARC.md), [README.md](../docs/bench-results/2026-10-04-community-2x-arc-pro-b60/README.md) |
| `STRATA_MMQ_GROUP_SORT` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_MMVQ_IL_75_PF` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_MMVQ_IL_89` | 文本 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [MMVQ_IL_TABLE.md](../docs/MMVQ_IL_TABLE.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_MMVQ_IL_PF` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [MMVQ_IL_TABLE.md](../docs/MMVQ_IL_TABLE.md) |
| `STRATA_MMVQ_IL_ROWS` | 开 / 关 | NVIDIA 与 AMD | [MMVQ_IL_TABLE.md](../docs/MMVQ_IL_TABLE.md) |
| `STRATA_MMVQ_KREG` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_MMVQ_WAVE_R` | 数字 | AMD | - |
| `STRATA_MMVQ_WIDE_32` | 数字 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_MOE_SH9` | 文本 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_MTP_2TIER_VOCAB` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_MTP_COND_GRAPH` | 开 / 关 | NVIDIA | - |
| `STRATA_MTP_CONF_TAU` | 文本 | NVIDIA 与 AMD、Intel Arc | - |
| `STRATA_MTP_DUAL_STREAM` | 开 / 关 | NVIDIA | - |
| `STRATA_MTP_FAST_PROB_SAMPLE` | 开 / 关 | NVIDIA | - |
| `STRATA_MTP_KEEP` | 开 / 关 | NVIDIA 与 AMD | [MULTI_GPU.md](MULTI_GPU.md) |
| `STRATA_MTP_Q8_SM60` | 开 / 关 | NVIDIA 与 AMD | [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_MTP_ROOM_MIN` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_MTP_STOCH_TAU` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_NATIVE_DENSE_ARENA` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_NC_CUDA_GRAPH` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_NIB_GU_PROTO` | 数字 | NVIDIA 与 AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_NOBORROW_KEEP_MIB` | 数字 | NVIDIA | - |
| `STRATA_NO_ARENA_THP` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [QWEN4_35B.md](QWEN4_35B.md), [TROUBLESHOOTING.md](TROUBLESHOOTING.md), [README.md](../docs/bench-results/2026-10-12-community-gfx1103/README.md) |
| `STRATA_NO_AVXVNNI` | 数字 | CPU | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_NO_STRP_PROFILE` | 开 / 关 | NVIDIA 与 AMD、Mac | - |
| `STRATA_NO_TQ_KERNELS` | 数字 | CPU | [GYRO.md](GYRO.md) |
| `STRATA_NUMA_ARENA` | 开 / 关 | NVIDIA 与 AMD、CPU | [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_NV8211` | 文本 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_NVFP4_DEC_SM120` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_NVFP4_DEC_WIDE_TC` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_NVFP4_SH9` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_NV_MIXED_DEFAULTS` | 开 / 关 | NVIDIA | - |
| `STRATA_OWNED_PRICE` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md), [INTEL.md](INTEL.md) |
| `STRATA_PARK_ASYNC` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PARK_COPY_THREADS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PARK_HOST_MEMCPY` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PARK_TRACE` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PARK_VRAM_MIB` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PARTIAL_PIN` | 数字 | NVIDIA 与 AMD、Intel Arc | [UNSLOTH_Q4.md](UNSLOTH_Q4.md) |
| `STRATA_PARTIAL_PIN_GIB` | 数字 | NVIDIA 与 AMD、Intel Arc | [UNSLOTH_Q4.md](UNSLOTH_Q4.md) |
| `STRATA_PATTN_GATED` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PATTN_SM60` | 数字 | NVIDIA 与 AMD | [OLDER_GPUS.md](OLDER_GPUS.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_PA_I8_GATED` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PA_I8_UNION` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PA_V2T` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PCIE_AUTO_CANON` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PCIE_FAST_LINK` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_PCIE_FRAC_DEFAULT` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [AMD_HIP.md](AMD_HIP.md), [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-10-20-0.2.1-idle-gpu/README.md) |
| `STRATA_PCIE_K_RULE` | 文本 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PCIE_MIN1` | 数字 | NVIDIA 与 AMD | [README.md](../docs/bench-results/2026-10-11-community-rtx3090-5600x-arena-pin-by-need/README.md) |
| `STRATA_PCIE_SIDE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PEER_AUTONOMOUS` | 数字 | NVIDIA 与 AMD | [SECOND_GPU.md](SECOND_GPU.md) |
| `STRATA_PEER_AUTONOMOUS_FORCE` | 开 / 关 | NVIDIA 与 AMD | [SECOND_GPU.md](SECOND_GPU.md) |
| `STRATA_PEER_AUTONOMOUS_LOSSY` | 开 / 关 | NVIDIA 与 AMD | [SECOND_GPU.md](SECOND_GPU.md) |
| `STRATA_PEER_DIRECT_SIGNAL` | 数字 | NVIDIA 与 AMD | [SECOND_GPU.md](SECOND_GPU.md) |
| `STRATA_PEER_HEAD_SPLIT` | 文本 | NVIDIA | [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_PEER_NO_P2P` | 数字 | NVIDIA 与 AMD | [SECOND_GPU.md](SECOND_GPU.md) |
| `STRATA_PENALTY_PROMPT` | 开 / 关 | NVIDIA 与 AMD、Intel Arc、Mac | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PF_ASYNC_PLE` | 开 / 关 | NVIDIA | - |
| `STRATA_PF_AUX_OVERLAP` | 开 / 关 | NVIDIA | - |
| `STRATA_PF_BATCH` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PF_BATCH_COPY` | 数字 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_PF_COMBINE16` | 开 / 关 | AMD | - |
| `STRATA_PF_DENSE_FP4` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PF_DMA_PAGEABLE` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_PF_F16_KQ23` | 开 / 关 | AMD | - |
| `STRATA_PF_FP4_ROW_SCALE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_FP4_V5` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_FP4_V5B` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_FUSED_F16` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PF_FUSED_IQ2S` | 文本 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PF_FUSED_IQD` | 开 / 关 | AMD | - |
| `STRATA_PF_FUSED_NATIVE` | 开 / 关 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md), [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PF_FUSED_NT` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PF_FUSED_Q2N` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_PF_FUSED_SM75` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PF_FUSED_SM75_DN` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_FUSED_WS` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PF_FUSE_INJECT` | 开 / 关 | NVIDIA | - |
| `STRATA_PF_GDN_DOUBLE_NP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PF_GDN_L2_ORDER` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_GEMM_MIN_N` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PF_GROUP_SCRATCH` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PF_HC_REGION` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PF_HC_WRITE_V8` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_I8` | 开 / 关 | Intel Arc | [INTEL_INT8_EXPERTS.md](INTEL_INT8_EXPERTS.md) |
| `STRATA_PF_MXFP8` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PF_MXFP8_CACHE_MIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PF_MXFP8_HCDOWN` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_MXFP8_IQD` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PF_MXFP8_MIN_T` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PF_MXFP8_MOE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PF_MXFP8_MOE_V2` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_MXFP8_N512` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_MXFP8_XCACHE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PF_OWN_CHUNK` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PF_OWN_KEEP_MIB` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_P1A_FL3` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_P1A_L2` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_PEER_CPU` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PF_PRUNE_L39` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_R16` | 开 / 关 | NVIDIA | - |
| `STRATA_PF_SG_DOT` | 开 / 关 | NVIDIA | - |
| `STRATA_PF_SKIP_DEAD_R16_UNPACK` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_SLOT_EVENTS` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PF_SWITCH_MIN_T` | 数字 | NVIDIA 与 AMD、Intel Arc | [AMD_HIP.md](AMD_HIP.md), [STRIX_HALO.md](STRIX_HALO.md), [README.md](../docs/bench-results/2026-10-09-community-4x-rx-7900-xt/README.md) |
| `STRATA_PF_UPMIX_FP4_FUSE` | 开 / 关 | NVIDIA | - |
| `STRATA_PF_W8A8_CACHE_MIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PF_WMMA` | 开 / 关 | NVIDIA | [NVIDIA_V100.md](NVIDIA_V100.md), [README.md](../docs/bench-results/2026-10-07-v100-prompt-experts/README.md) |
| `STRATA_PF_WMMA2` | 开 / 关 | NVIDIA 与 AMD | [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_PIN_BY_NEED` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [DOCKER.md](DOCKER.md), [TERMINAL_LAUNCH.md](TERMINAL_LAUNCH.md) |
| `STRATA_PIN_GUARD` | 数字 | NVIDIA 与 AMD | [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| `STRATA_PIN_RESERVE_GIB` | 数字 | NVIDIA 与 AMD | [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| `STRATA_PIN_XFER` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PIPED_CONCURRENT` | 数字 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md), [BATCHING.md](../docs/BATCHING.md), [QWEN4_35B.md](QWEN4_35B.md) |
| `STRATA_PIPED_CONCURRENT_PRIO` | 数字 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_PIPED_DECODE_MAX_MS` | 数字 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_PIPED_DECODE_MIN_MS` | 数字 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_PIPED_LAUNCH_FIRST` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PIPED_MTP` | 文本 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_PIPED_READ_PIECE` | 数字 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_PIPELINE_AUTO` | 文本 | NVIDIA 与 AMD、Intel Arc | [MULTI_GPU.md](MULTI_GPU.md) |
| `STRATA_PIPELINE_DEBUG` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [MULTI_GPU.md](MULTI_GPU.md) |
| `STRATA_PIPE_ADAPT_EVERY` | 文本 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_PIPE_BYIELD_NODRAIN` | 开 / 关 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_PLE_BONUS_EARLY` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PLE_COMPACT` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-12-06-community-rx-6900-xt-qwen4-35b-a3b-q6k-384k/README.md) |
| `STRATA_PLE_COPY_STREAM` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-12-06-community-rx-6900-xt-qwen4-35b-a3b-q6k-384k/README.md) |
| `STRATA_POOL_CCD_LOCAL` | 开 / 关 | CPU | - |
| `STRATA_POOL_CORES` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md), [release-notes-0.2.2.md](../docs/release-notes-0.2.2.md) |
| `STRATA_POOL_SPIN_US` | 数字 | CPU | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_POOL_STATIC` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PP890_LOG` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_PREFILL_ALWAYS_BORROW` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PREFILL_AUTO_MAX` | 数字 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PREFILL_BORROW` | 开 / 关 | NVIDIA 与 AMD | [STRIX_HALO.md](STRIX_HALO.md), [STRIX_HALO_WINDOWS.md](STRIX_HALO_WINDOWS.md) |
| `STRATA_PREFILL_CPU_SHARE_BATCH` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PREFILL_CPU_SHARE_MAX` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PREFILL_CPU_SHARE_NT` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PREFILL_DENSE_I8_TC` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PREFILL_EQUAL` | 文本 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md), [INTEL.md](INTEL.md), [README.md](../docs/bench-results/2026-10-08-community-2x-rtx3080-20gb-ud-q4-k-xl-512k-pool/README.md) |
| `STRATA_PREFILL_FIRST` | 数字 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_PREFILL_HELP` | 数字 | NVIDIA 与 AMD、Intel Arc | [BATCHING.md](../docs/BATCHING.md), [GYRO.md](GYRO.md), [MULTI_GPU.md](MULTI_GPU.md) |
| `STRATA_PREFILL_HELP_FRAC` | 数字 | NVIDIA 与 AMD、Intel Arc | [MULTI_GPU.md](MULTI_GPU.md) |
| `STRATA_PREFILL_HOST_PLAN` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [release-notes-0.2.0.md](../docs/release-notes-0.2.0.md) |
| `STRATA_PREFILL_ISSUER` | 数字 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PREFILL_LAYER_MAJOR` | 文本 | NVIDIA 与 AMD | [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_PREFILL_MMQ` | 数字 | NVIDIA 与 AMD、Intel Arc | [AMD_HIP_PERFORMANCE.md](AMD_HIP_PERFORMANCE.md), [INTEL.md](INTEL.md), [INTEL_INT8_EXPERTS.md](INTEL_INT8_EXPERTS.md) |
| `STRATA_PREFILL_PIPE` | 数字 | NVIDIA 与 AMD | [MULTI_GPU.md](MULTI_GPU.md) |
| `STRATA_PREFILL_RAM_RESERVE_MIB` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PREFILL_ROUTED_STREAM` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PREFILL_ROUTED_STREAM_DEPTH` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PREFILL_STAGED_SPARSE_EV` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PREFILL_STAGE_GRP` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PREFILL_STREAM_ALL` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_PREFILL_YIELD_TOKENS` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_PREFILL_YIELD_TOKENS_EXACT` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_PREFIX_AUTO_CKPT` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_PREFIX_COW` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | - |
| `STRATA_PRIMARY_DEVICE` | 数字 | NVIDIA 与 AMD | [SECOND_GPU.md](SECOND_GPU.md) |
| `STRATA_PROMPT_ATTN_IMMA` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PROMPT_ATTN_P2` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_PROMPT_ATTN_UNION` | 数字 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_PROMPT_DIRECT` | 开 / 关 | NVIDIA 与 AMD | [QUANTS.md](QUANTS.md) |
| `STRATA_PW_WITH_BATCH` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md), [INTEL.md](INTEL.md) |
| `STRATA_Q2_BITPLANE` | 开 / 关 | CPU | [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-10-09-community-rtx-5060-ti-e5-2680-v4/README.md) |
| `STRATA_Q36_CKPT_EVERY` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_Q36_CKPT_N` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_Q36_FIXED_SLOTS` | 开 / 关 | NVIDIA 与 AMD | [QWEN36.md](QWEN36.md) |
| `STRATA_Q36_MTP_SAMPLED` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_Q36_PEER_FIXED` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_Q36_PEER_SWAPS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_Q36_PEER_SWAP_MIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_Q36_PEER_SWAP_QUIET` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_Q36_READ_WINDOWS` | 数字 | NVIDIA 与 AMD | [QWEN36.md](QWEN36.md) |
| `STRATA_Q36_VERIFY` | 开 / 关 | NVIDIA 与 AMD | [QWEN36.md](QWEN36.md) |
| `STRATA_Q4S_EXACT` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | - |
| `STRATA_Q4S_PCIE_TIER_KEEP_MIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_Q4S_PCIE_TIER_MIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_Q4S_R97_SDOT4` | 开 / 关 | AMD | - |
| `STRATA_Q4_ARCH` | 开 / 关 | NVIDIA 与 AMD、Mac | - |
| `STRATA_Q4_ARCH_EXACT` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | - |
| `STRATA_Q6_PLANAR` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_Q8_GATHER_WIDE` | 开 / 关 | NVIDIA | [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_Q8_INPLACE` | 开 / 关 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md), [NVIDIA_V100.md](NVIDIA_V100.md), [README.md](../docs/bench-results/2026-12-29-community-rx-6800xt-qwen4-35b-a3b-balanced/README.md) |
| `STRATA_Q8_INPLACE_MIN_OUT` | 数字 | NVIDIA 与 AMD | [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_Q8_PACKED_FORCE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_Q8_SM60` | 开 / 关 | NVIDIA 与 AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_Q8_SOA_SM120` | 文本 | NVIDIA | - |
| `STRATA_Q8_TC_OP_M16N8K32` | 文本 | NVIDIA | - |
| `STRATA_Q8_TC_V2_RING3` | 开 / 关 | NVIDIA | - |
| `STRATA_Q8_V70` | 数字 | NVIDIA 与 AMD | [NVIDIA_V100.md](NVIDIA_V100.md), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_QSA_ATTN_BATCH64` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_QSA_CLUSTER` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_QSA_GATE_Q8_FUSE` | 数字 | NVIDIA | - |
| `STRATA_QSA_K8V4_TC` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_QSA_LSA_SCAN` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_QSA_LSA_SCAN_EXACT` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_QSA_PA_V3` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_QSA_Q4_I8V3` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_QSA_SCORES_TRANSPOSED` | 文本 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_QSA_SELECT_H16` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_QSA_SPLIT_ATTN` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_QSA_SPLIT_MAX_SP` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_QSA_TOPK_SCAN` | 文本 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_QSA_WARD_LSA` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_QSA_WARD_LSA_EXACT` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_QUEUE_PROFILING` | 开 / 关 | Intel Arc | - |
| `STRATA_R9700_Q4_EXACT` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_RAM_ADAPT` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_RAM_KEEP_GIB` | 数字 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md), [DETAILS.md](../docs/DETAILS.md), [UNSLOTH_Q4.md](UNSLOTH_Q4.md) |
| `STRATA_RDNA23` | 开 / 关 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md), [EXPERTDEC.md](EXPERTDEC.md), [QWEN4_35B.md](QWEN4_35B.md) |
| `STRATA_RDNA23_EXACT` | 开 / 关 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md), [QWEN4_35B.md](QWEN4_35B.md), [README.md](../docs/bench-results/2026-12-16-rdna23-rx-6900-xt/README.md) |
| `STRATA_RDNA23_FORCE_7900_SHARE` | 开 / 关 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_RDNA23_MTP_SUB` | 开 / 关 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_RDNA23_PLE_QD` | 数字 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_RDNA23_SPEC` | 数字 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_RDNA23_THREADS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_RDNA2_PA_I8` | 开 / 关 | AMD | - |
| `STRATA_RDNA2_SGEMM` | 数字 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md), [README.md](../docs/bench-results/2026-10-04-rdna2-fp16-prompt/README.md) |
| `STRATA_RDNA_Q6K` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_RDNA_Q80_WMMA` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_REPEATABLE` | 数字 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md), [DETERMINISM.md](DETERMINISM.md) |
| `STRATA_RESIDENT_HEADROOM_GIB` | 数字 | NVIDIA 与 AMD、Intel Arc | [AMD_HIP.md](AMD_HIP.md), [DETAILS.md](../docs/DETAILS.md), [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| `STRATA_RESIDENT_PLAN_FAST` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_ROCBLAS_TUNING` | 开 / 关 | AMD | [AMD_HIP.md](AMD_HIP.md), [README.md](../docs/bench-results/2026-10-05-rdna2-rocblas-table/README.md), [README.md](../docs/bench-results/2026-10-06-community-2x-rx-6900xt-0.1.40.1/README.md) |
| `STRATA_ROCBLAS_VERBOSE` | 文本 | AMD | [AMD_HIP.md](AMD_HIP.md), [README.md](../docs/bench-results/2026-10-05-rdna2-rocblas-table/README.md) |
| `STRATA_ROOT_CKPT_EXACT` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_ROPE_TABLE_SKIP` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_ROUTER_FUSED` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_ROUTER_WIDE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_ROUTE_PER_TOKEN` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_ROUTE_PRIOR` | 数字 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md), [release-notes-0.2.0.md](../docs/release-notes-0.2.0.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_ROUTE_RESIDENT` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_ROUTE_RESIDENT_MTP` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_ROUTE_TAIL_RENORM` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_RTX30_Q4` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_RTX30_Q4_DEVHITS` | 文本 | NVIDIA | - |
| `STRATA_RTX30_Q4_GDN_BV8` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_RTX30_Q4_GDN_RECOV_MS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_RTX30_Q4_HYST` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_RTX30_Q4_LM` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_RTX30_Q4_LM_BELOW` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_RTX30_Q4_LM_T` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_RTX30_Q4_SPEC_EV` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SCORES_HALVE` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_SCORES_THREAD_BR` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_SCORES_THREAD_TRACE` | 开 / 关 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md), [README.md](../docs/bench-results/2026-10-11-gfx1100-qsa-scores/README.md) |
| `STRATA_SELECT_F16` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SELECT_F16_DYN_STRIDE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SELECT_F16_FAST` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SELECT_F16_FP32_NORM` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SELECT_F16_SINGLEPASS` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_SELECT_LONG` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [NVIDIA_V100.md](NVIDIA_V100.md), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_SELECT_LONG_AT` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_SELECT_SIMT` | 开 / 关 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md), [DETAILS.md](../docs/DETAILS.md), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_SELECT_TC_V2` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SELECT_TIE_FAST` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SELECT_TP_MIN_BLOCKS` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SELECT_TWO_PASS_CHECK` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SELECT_TWO_PASS_MIN` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SELECT_XMX` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_SFX_RAW_GUARD` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SFX_RAW_MAX_T` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_SFX_TAIL_MIN_MATCH` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_SHARED_KV_CELLS` | 数字 | NVIDIA 与 AMD、Intel Arc | - |
| `STRATA_SHARED_KV_POOL` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | - |
| `STRATA_SIDE_REQ_INPLACE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SLOT_CKPT_CARRY_MIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_SLOT_CKPT_CHAIN_MIB` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_SLOT_GDN_ELASTIC` | 文本 | NVIDIA | - |
| `STRATA_SLOT_KV_ELASTIC` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_SLOT_SLIM` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | - |
| `STRATA_SM120_5070` | 文本 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SM120_QWEN4_OPS` | 开 / 关 | NVIDIA | - |
| `STRATA_SM120_UNMEASURED` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SM70_TABLE` | 数字 | NVIDIA 与 AMD | [COMMUNITY_BENCHMARKS.md](../docs/COMMUNITY_BENCHMARKS.md), [DETAILS.md](../docs/DETAILS.md), [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_SM86_DOWN_WS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_SM89_PERF` | 文本 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SOLO_DF2_DEFER` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SPEC_B2_EV_GAIN` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_SPEC_B2_ROPE_FIX` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SPEC_B3_EV_GAIN` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_SPEC_BLOCK3` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SPEC_COUPLED` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SPEC_CTRL_V2` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SPEC_DC_CHAIN_B2` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SPEC_DINKELBACH` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SPEC_FIXED` | 开 / 关 | NVIDIA 与 AMD | [DETERMINISM.md](DETERMINISM.md), [DETERMINISTIC.md](DETERMINISTIC.md) |
| `STRATA_SPEC_FIXED_TABLE` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_SPEC_GUMBEL` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-10-08-community-rtx4090-iq3xxs-200k-code/README.md), [README.md](../docs/bench-results/2026-10-08-community-rtx4090-iq3xxs-200k-ru/README.md) |
| `STRATA_SPEC_MID_SPLICE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SPEC_MIN_TEMP` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SPEC_PROB` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_SPEC_PROB_GATE` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SPEC_SNAP_WIDE` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SPEC_WATCH` | 数字 | NVIDIA 与 AMD | [release-notes-0.2.2.md](../docs/release-notes-0.2.2.md) |
| `STRATA_SPIN_MAX` | 数字 | Intel Arc | - |
| `STRATA_SPLIT_BY_HELD` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SPLIT_COMMIT_ASYNC` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SPLIT_DFLASH2` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_SPLIT_HEADROOM` | 数字 | Intel Arc | [INTEL_ARC.md](INTEL_ARC.md) |
| `STRATA_SPLIT_HEADROOM_TOL` | 数字 | Intel Arc | [INTEL_ARC.md](INTEL_ARC.md) |
| `STRATA_SPLIT_LINK_MIN` | 文本 | NVIDIA 与 AMD | [MULTI_GPU.md](MULTI_GPU.md) |
| `STRATA_SPLIT_MTP_BATCH` | 文本 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md), [MULTI_GPU.md](MULTI_GPU.md), [README.md](../docs/bench-results/2026-10-08-community-2x-rtx3080-20gb-ud-q4-k-xl-512k-pool/README.md) |
| `STRATA_SPLIT_OVERLAP` | 数字 | NVIDIA 与 AMD | [LOOPED_ADAPTER.md](LOOPED_ADAPTER.md), [MULTI_GPU.md](MULTI_GPU.md), [README.md](../docs/bench-results/2026-10-20-0.2.1-idle-gpu/README.md) |
| `STRATA_SPLIT_UNIFORM` | 开 / 关 | NVIDIA 与 AMD | [MULTI_GPU.md](MULTI_GPU.md) |
| `STRATA_SPLIT_WAIT_MS` | 数字 | NVIDIA 与 AMD | [MULTI_GPU.md](MULTI_GPU.md) |
| `STRATA_SSD_GBPS` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_STAGER_SLEEP` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-10-08-community-2x-rtx3080-20gb-ud-q4-k-xl-512k-pool/README.md), [README.md](../docs/bench-results/2026-10-08-community-rtx4090-iq3xxs-200k-code/README.md) |
| `STRATA_STAGER_SSD` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_STAGE_PIN` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_STATE_HASH` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [SPLIT_SERVE.md](SPLIT_SERVE.md) |
| `STRATA_SUFFIX_CONS` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_SUFFIX_DIGIT0` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_SUFFIX_SHADOW` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SUFFIX_V2` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SUFFIX_V3` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_SYCL_A770_FAST` | 开 / 关 | Intel Arc | - |
| `STRATA_SYCL_BMG_EXPERT_WINDOW` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_SYCL_EXPERT_VMM` | 开 / 关 | Intel Arc | - |
| `STRATA_SYCL_GEMM_STAGE` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_SYCL_IQ2_XXS_I8` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md), [INTEL_INT8_EXPERTS.md](INTEL_INT8_EXPERTS.md) |
| `STRATA_SYCL_KQ_I8` | 开 / 关 | Intel Arc | - |
| `STRATA_SYCL_MIRROR_KEEP` | 开 / 关 | Intel Arc | - |
| `STRATA_SYCL_NO_GRAPH` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_SYCL_NO_XMX` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_SYCL_Q4S_PARTIAL` | 开 / 关 | Intel Arc | - |
| `STRATA_SYCL_QWEN4_BMG_PARTIAL` | 开 / 关 | Intel Arc | - |
| `STRATA_SYCL_QWEN4_GDN_C16` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_SYCL_TLA_ATTN` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_TEST_BELL_SLEEP_US` | 数字 | NVIDIA 与 AMD | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_TINY_CACHE` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_TOPK_512` | 文本 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_TOPK_MULTI` | 开 / 关 | NVIDIA 与 AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_TOPK_OLD` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [AMD_HIP.md](AMD_HIP.md), [DETAILS.md](../docs/DETAILS.md), [INTEL.md](INTEL.md) |
| `STRATA_TOPK_SPLIT_AT` | 开 / 关 | NVIDIA | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_TOPK_WIDE_V2` | 数字 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_TP` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_TP_STAGED` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_TQ_ISA` | 开 / 关 | CPU | [GYRO.md](GYRO.md) |
| `STRATA_UMA_COHERENT` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_UMA_HEADROOM_GIB` | 数字 | NVIDIA 与 AMD、Intel Arc | [INTEL.md](INTEL.md), [INTEL_ARC.md](INTEL_ARC.md), [STRIX_HALO.md](STRIX_HALO.md) |
| `STRATA_UNBUFFERED_LOAD` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | [QUANTS.md](QUANTS.md), [TROUBLESHOOTING.md](TROUBLESHOOTING.md), [README.md](../docs/bench-results/2026-10-01-community-rtx-5090-5950x/README.md) |
| `STRATA_UNIEP_COMM_COMP` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_UNIEP_MULTICAST` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_UNIEP_MULTICAST_EXACT` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_UNIFIED_STARTUP` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_USM_HOST_CAP_MIB` | 数字 | Intel Arc | - |
| `STRATA_USM_HOST_CHUNK_MIB` | 数字 | Intel Arc | - |
| `STRATA_VERIFY_ALL_SLOTS` | 开 / 关 | Intel Arc | [INTEL.md](INTEL.md) |
| `STRATA_VERIFY_EARLY_PLE_FLAG` | 数字 | NVIDIA 与 AMD | [release-notes-0.2.2.md](../docs/release-notes-0.2.2.md) |
| `STRATA_VERIFY_NO_HOST` | 开 / 关 | Intel Arc | [A770_SPEED_SPEC.md](../docs/A770_SPEED_SPEC.md), [INTEL.md](INTEL.md), [INTEL_ARC.md](INTEL_ARC.md) |
| `STRATA_VERIFY_TIMEOUT_S` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_VERIFY_W8A8` | 数字 | NVIDIA 与 AMD | - |
| `STRATA_VHEAD_BITPLANE` | 开 / 关 | NVIDIA 与 AMD | [AGENTS.md](../docs/../AGENTS.md) |
| `STRATA_VISION_ONDEMAND` | 数字 | Mac | - |
| `STRATA_VISION_SIMD` | 开 / 关 | NVIDIA 与 AMD | - |
| `STRATA_VOLTA_FOREVER` | 文本 | NVIDIA 与 AMD | - |
| `STRATA_VRAM_FREE` | 开 / 关 | NVIDIA 与 AMD | [DETAILS.md](../docs/DETAILS.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_WATCHDOG_S` | 文本 | NVIDIA 与 AMD、Intel Arc | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_WDDM_BUDGET` | 数字 | AMD、Intel Arc | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_WIN_LONG_CHUNK` | 数字 | NVIDIA | - |
| `STRATA_XMXG_SMALL_BELOW` | 数字 | Intel Arc | - |
| `STRATA_XTX_Q4` | 开 / 关 | NVIDIA 与 AMD | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_ZERO_COPY_COMBINE` | 数字 | NVIDIA 与 AMD | - |

## 回到更早行为的开关（326）

这些行为默认开启。设置开关会回到更早的行为；register 里的备注说明哪个版本让它成为默认。

| 设置 | 值 | 适用于 | 引擎中自何版命名 | 描述于 |
|---|---|---|---|---|
| `STRATA_A770_Q6_U16` | 数字 | Intel Arc | - | - |
| `STRATA_ADAPT_PROMPT_WARM` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_ADAPT_SIGNAL` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_ADAPT_ZERO_STALL` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | - | - |
| `STRATA_ATTN_PRE75_F16` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_ATTN_V3` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_B70_W4_HEAD` | 开 / 关 | Intel Arc | - | - |
| `STRATA_BATCH_DF2_FUSED` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_BATCH_GROUPS_AUTO` | 数字 | Intel Arc | v0.2.16 | - |
| `STRATA_BATCH_GROUPS_NV_SERIAL` | 文本 | NVIDIA 与 AMD | v0.2.16 | [BATCHING.md](../docs/BATCHING.md), [release-notes-0.2.1.md](../docs/release-notes-0.2.1.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_BATCH_MTP_SERIAL` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_BMG_GGUF_DEV_I8` | 开 / 关 | Intel Arc | - | - |
| `STRATA_BMG_GGUF_FUSED_GU` | 开 / 关 | Intel Arc | - | [INTEL.md](INTEL.md) |
| `STRATA_BMG_GGUF_KQ_PANELS` | 开 / 关 | Intel Arc | - | [INTEL.md](INTEL.md) |
| `STRATA_BMG_MMVF_SG16` | 开 / 关 | Intel Arc | - | - |
| `STRATA_BW_DEEP_SPEC` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_CHATS` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_CONVERT_THREADS` | 数字 | NVIDIA 与 AMD | v0.2.17 | - |
| `STRATA_COPY_FAST` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_CPU_ZEN5` | 数字 | CPU | - | - |
| `STRATA_CUDA_ROUTER_OLD` | 开 / 关 | NVIDIA 与 AMD | v0.2.29 | - |
| `STRATA_DEFAULTS` | 文本 | NVIDIA 与 AMD | v0.2.16 | [AMD_HIP.md](AMD_HIP.md), [BATCHING.md](../docs/BATCHING.md), [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_DENSE_GEMM_ESIMD` | 开 / 关 | Intel Arc | v0.2.25 | - |
| `STRATA_DENSE_GEMM_PK` | 开 / 关 | Intel Arc | v0.2.25 | - |
| `STRATA_DENSE_WIDE` | 数字 | NVIDIA | - | - |
| `STRATA_DENSE_WIDE_FORM` | 数字 | NVIDIA | - | - |
| `STRATA_DEQUANT_WIDE` | 数字 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [OLDER_GPUS.md](OLDER_GPUS.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_DF2_ATTN_F16` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_DF2_ATTN_TC` | 开 / 关 | NVIDIA 与 AMD | v0.2.19 | - |
| `STRATA_DF2_BF16_RING` | 开 / 关 | NVIDIA 与 AMD | v0.2.29 | - |
| `STRATA_DF2_CTX_BATCH` | 开 / 关 | NVIDIA 与 AMD | v0.2.19 | - |
| `STRATA_DF2_HEAD_Q4` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_DF2_KV_BF16` | 开 / 关 | Intel Arc | - | - |
| `STRATA_DF2_TREE16_CAL` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_DOT_X4` | 文本 | CPU | v0.2.21 | - |
| `STRATA_DRAFT_FUSE` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_EP_PREFILL` | 数字 | Intel Arc | v0.2.30 | [INTEL.md](INTEL.md) |
| `STRATA_ES_FAST` | 开 / 关 | Intel Arc | - | - |
| `STRATA_EXPERT_FAST` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_EXPERT_I8` | 文本 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_EXPERT_WIDE` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_FILE_TIER_IDLE` | 数字 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_GATE_LOW` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_GFX1151_CHUNK` | 文本 | AMD | v0.2.16 | [release-notes-0.2.3.md](../docs/release-notes-0.2.3.md), [STRIX_HALO.md](STRIX_HALO.md), [STRIX_HALO_WINDOWS.md](STRIX_HALO_WINDOWS.md) |
| `STRATA_GFX1151_DEFAULTS` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [STRIX_HALO.md](STRIX_HALO.md), [STRIX_HALO_WINDOWS.md](STRIX_HALO_WINDOWS.md) |
| `STRATA_GFX11_DEFAULTS` | 开 / 关 | NVIDIA 与 AMD | v0.2.19 | - |
| `STRATA_GFX11_EXP8` | 文本 | AMD | v0.2.19 | - |
| `STRATA_GFX11_WMMA_DEFAULTS` | 开 / 关 | NVIDIA 与 AMD | v0.2.19 | - |
| `STRATA_GFX12_DEFAULTS` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [AMD_HIP.md](AMD_HIP.md), [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_GFX12_EXP8` | 文本 | AMD | v0.2.20 | - |
| `STRATA_GLIMMER_SM120_MASK` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_GLIMMER_TP_SYNC_HOST` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_GR_DOWN_RPW` | 数字 | NVIDIA 与 AMD | v0.2.28 | - |
| `STRATA_GR_V3` | 数字 | NVIDIA 与 AMD、Intel Arc | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [INTEL.md](INTEL.md), [README.md](../docs/bench-results/2026-10-03-community-rx7900xtx-rocm102-nightly/README.md) |
| `STRATA_GU_NT512` | 开 / 关 | NVIDIA 与 AMD | v0.2.28 | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_HC_FAST` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_HC_Q8_ALL_STAGES` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_HC_TRIGGER` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_HIPBLASLT` | 数字 | AMD | v0.2.19 | - |
| `STRATA_HIP_BOUNCE_RING` | 开 / 关 | AMD | - | - |
| `STRATA_HIP_CPU_SPLIT` | 开 / 关 | AMD | v0.2.21 | - |
| `STRATA_HIP_EXP8` | 文本 | AMD | v0.2.20 | - |
| `STRATA_HIP_MAPPED_COHERENT` | 开 / 关 | NVIDIA 与 AMD | v0.2.19 | - |
| `STRATA_HIP_PREBIND_MTP` | 开 / 关 | AMD | - | - |
| `STRATA_HIP_QUEUE_PRIME` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [AMD_HIP.md](AMD_HIP.md), [release-notes-0.2.1.md](../docs/release-notes-0.2.1.md), [release-notes-0.2.2.md](../docs/release-notes-0.2.2.md) |
| `STRATA_HIP_RAM_PIN` | 开 / 关 | AMD | - | - |
| `STRATA_HIP_RDNA2_GEMM` | 开 / 关 | AMD | v0.2.23 | - |
| `STRATA_HIP_VMM_FLUSH` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_HY4_FLASH_DFLY_LM2BIT` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_HY4_FLASH_IDX_CERT132` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_HY4_FLASH_PREFILL_LM_PINGPONG` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_HY4_FLASH_SM120_Q1_0` | 开 / 关 | NVIDIA | - | - |
| `STRATA_HY4_FLASH_SM86_XOR_MLA` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_I8_SM70` | 文本 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_IGPU_DEFAULTS` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_IGPU_PROMPT_SET` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [AMD_HIP.md](AMD_HIP.md), [RADEON_780M.md](RADEON_780M.md), [release-notes-0.2.1.md](../docs/release-notes-0.2.1.md) |
| `STRATA_IL_PAD` | 数字 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_INK_5090_DRAFTPOL` | 文本 | NVIDIA | v0.2.24 | - |
| `STRATA_INK_5090_PF_ATOMIC` | 开 / 关 | NVIDIA 与 AMD | v0.2.24 | - |
| `STRATA_INK_B70_OFF` | 文本 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_CHUNK_AUTO` | 数字 | NVIDIA 与 AMD | v0.2.21 | - |
| `STRATA_INK_CTRL_ROUTER_FP8` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_INK_DF2_NO_Q4_SCREEN` | 开 / 关 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_ELASTIC_COMPACT` | 文本 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_INK_ELASTIC_EXPERTS` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | [INKLING_KV.md](INKLING_KV.md) |
| `STRATA_INK_ELASTIC_MACRO_HOST` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_INK_ELASTIC_MULTI` | 开 / 关 | AMD | v0.2.25 | - |
| `STRATA_INK_ELASTIC_STAGE` | 开 / 关 | AMD | v0.2.25 | - |
| `STRATA_INK_EXACT_GRAPH` | 开 / 关 | NVIDIA 与 AMD | v0.2.21 | - |
| `STRATA_INK_EXACT_ROWS` | 开 / 关 | AMD | v0.2.21 | - |
| `STRATA_INK_GFX11_FAST` | 开 / 关 | AMD | - | - |
| `STRATA_INK_GGUF_CHUNK256` | 开 / 关 | NVIDIA 与 AMD | v0.2.23 | - |
| `STRATA_INK_GGUF_COMPACT` | 开 / 关 | NVIDIA 与 AMD | v0.2.23 | - |
| `STRATA_INK_GGUF_SPEC` | 开 / 关 | NVIDIA 与 AMD | v0.2.23 | - |
| `STRATA_INK_GGUF_TYPED` | 开 / 关 | Mac | - | - |
| `STRATA_INK_GQA_SHARED` | 开 / 关 | AMD | - | - |
| `STRATA_INK_INTELARC_NO_Q8_UNEMBED` | 开 / 关 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_IQ4NL_TC` | 开 / 关 | NVIDIA 与 AMD | v0.2.23 | - |
| `STRATA_INK_IQ_TC` | 开 / 关 | NVIDIA 与 AMD | v0.2.23 | - |
| `STRATA_INK_IQ_TC_MASK` | 数字 | NVIDIA 与 AMD | v0.2.23 | - |
| `STRATA_INK_KEEP_MAPPED_PAGES` | 开 / 关 | NVIDIA 与 AMD | v0.2.21 | - |
| `STRATA_INK_KV_VMM` | 开 / 关 | NVIDIA 与 AMD | v0.2.24 | [INKLING_KV.md](INKLING_KV.md) |
| `STRATA_INK_LANE_PROBE_OLD` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | [INKLING_KV.md](INKLING_KV.md) |
| `STRATA_INK_MOE_V1` | 开 / 关 | NVIDIA 与 AMD | v0.2.21 | - |
| `STRATA_INK_M_INVARIANT` | 开 / 关 | NVIDIA 与 AMD、Mac | - | - |
| `STRATA_INK_NO_B70_DEFAULTS` | 开 / 关 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_NO_B70_KERNELS` | 开 / 关 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_NO_CAND` | 开 / 关 | NVIDIA 与 AMD | v0.2.21 | - |
| `STRATA_INK_NO_DF2_XMX_SCR` | 文本 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_NO_EXACT_XMX` | 开 / 关 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_NO_EXACT_XMX_ATTN` | 开 / 关 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_NO_GGUF_DP4A` | 开 / 关 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_NO_GRAPH_WARMUP` | 开 / 关 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_NO_PLD` | 文本 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_NO_Q8_XMX` | 文本 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_NO_QUEST` | 文本 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_NO_SG32_MOE` | 文本 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_NO_SPEC_TREE` | 开 / 关 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_NO_TURBO_CODA_SF4` | 开 / 关 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_NO_XMX_ATTN` | 文本 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_NO_XMX_SPLITK` | 文本 | Intel Arc | v0.2.25 | - |
| `STRATA_INK_OOM_RETRY` | 数字 | NVIDIA 与 AMD | v0.2.21 | - |
| `STRATA_INK_PASCAL_DP4A` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_INK_PF_MOE` | 数字 | AMD | - | - |
| `STRATA_INK_PF_TILE` | 开 / 关 | NVIDIA 与 AMD | v0.2.21 | - |
| `STRATA_INK_PIN_GB` | 开 / 关 | NVIDIA 与 AMD | v0.2.21 | - |
| `STRATA_INK_PREFILL_MIN_SLOT` | 数字 | NVIDIA 与 AMD | v0.2.24 | - |
| `STRATA_INK_PREFILL_REUSE_KV` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_INK_PROMOTE_ASYNC` | 文本 | AMD | v0.2.21 | - |
| `STRATA_INK_Q80_TC` | 数字 | NVIDIA 与 AMD | v0.2.21 | - |
| `STRATA_INK_Q80_TILED_TC` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_INK_Q8_0_DENSE` | 开 / 关 | NVIDIA 与 AMD | v0.2.21 | - |
| `STRATA_INK_ROCBLAS` | 开 / 关 | AMD | - | - |
| `STRATA_INK_ROUTER_FP16` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_INK_RTX5060TI` | 文本 | NVIDIA | v0.2.23 | [INKLING_SM120.md](INKLING_SM120.md) |
| `STRATA_INK_RTX5060TI_EXACT` | 文本 | NVIDIA | v0.2.23 | [INKLING_SM120.md](INKLING_SM120.md) |
| `STRATA_INK_RTX5090` | 文本 | NVIDIA | v0.2.23 | [INKLING_SM120.md](INKLING_SM120.md) |
| `STRATA_INK_RTX5090_EXACT` | 文本 | NVIDIA | v0.2.23 | [INKLING_SM120.md](INKLING_SM120.md) |
| `STRATA_INK_SAMPLED_SPEC` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_INK_SK_GEMV` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_INK_SM120_PF` | 数字 | NVIDIA | v0.2.21 | - |
| `STRATA_INK_SM120_PFQ` | 开 / 关 | NVIDIA | v0.2.23 | - |
| `STRATA_INK_SPLIT` | 开 / 关 | NVIDIA 与 AMD | v0.2.21 | - |
| `STRATA_INK_TC_ATTN_DEFAULT` | 开 / 关 | NVIDIA 与 AMD | v0.2.26 | [INKLING_SM120.md](INKLING_SM120.md) |
| `STRATA_INK_TIER` | 开 / 关 | NVIDIA 与 AMD | v0.2.21 | - |
| `STRATA_INK_VISION_ARENA_BORROW` | 开 / 关 | AMD | - | - |
| `STRATA_INK_VOLTA_I8H` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_INK_VRAM_GUARD` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | [INKLING_KV.md](INKLING_KV.md) |
| `STRATA_IQ_MT_MIN` | 开 / 关 | NVIDIA 与 AMD、CPU | v0.2.16 | [BATCHING.md](../docs/BATCHING.md), [DETAILS.md](../docs/DETAILS.md), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_KEEP_MAPPING` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_KQP_B70` | 开 / 关 | Intel Arc | v0.2.34 | - |
| `STRATA_KQP_CUDA` | 文本 | NVIDIA 与 AMD | v0.2.34 | - |
| `STRATA_KQP_PARALLEL` | 文本 | NVIDIA 与 AMD | v0.2.34 | - |
| `STRATA_KV_AUTO_RESIDENT` | 文本 | NVIDIA 与 AMD、Intel Arc | v0.2.35 | - |
| `STRATA_KV_HOST_DMA` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | v0.2.16 | [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| `STRATA_KV_SSD_SPILL` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_L2_LOADER` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_L2_LOADER_WIDE` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_L32_BIGSLOTS` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_L32_BUFFERED` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_L32_GATE_ROWS` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_L32_LAZY_KV` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_L32_MLA_EXPANDED` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_L32_MLA_EXP_MODE` | 数字 | Intel Arc | v0.2.25 | - |
| `STRATA_L32_MLA_FD_ORIG` | 开 / 关 | Intel Arc | v0.2.25 | - |
| `STRATA_L32_MTP_FLOOR` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_L32_MTP_GROUPED` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_L32_MTP_PLAIN` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_L32_MTP_POOL` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_L32_PF_VERIFY` | 数字 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_L32_PRELOAD` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_L32_SPAN_HINT` | 数字 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_L32_SPEC_SPAN` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_L32_TIER_GROUPED_OFF` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_L32_W2_PACK` | 数字 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_LATE_Z` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_LOOKUP_MAX_T` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_LOOP_VHEAD_ORDER` | 开 / 关 | NVIDIA 与 AMD | - | [LOOPED_ADAPTER.md](LOOPED_ADAPTER.md) |
| `STRATA_MEM_CREDIT_INACTIVE` | 文本 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_MEM_GUARD_SUBTRACT_PLE` | 文本 | NVIDIA 与 AMD | - | - |
| `STRATA_METAL_ARENA_FROM_AVAIL` | 数字 | Mac | v0.2.28 | - |
| `STRATA_METAL_DF2_CHAIN` | 开 / 关 | Mac | - | - |
| `STRATA_METAL_DF2_OVERLAP` | 数字 | Mac | - | - |
| `STRATA_METAL_FQ8` | 开 / 关 | Mac | - | - |
| `STRATA_METAL_LDB` | 开 / 关 | Mac | v0.2.16 | - |
| `STRATA_METAL_MMA_DENSE` | 开 / 关 | Mac | - | - |
| `STRATA_METAL_MTP_OVERLAP` | 开 / 关 | Mac | v0.2.16 | - |
| `STRATA_METAL_MTP_Q8` | 开 / 关 | Mac | v0.2.16 | [MAC.md](MAC.md) |
| `STRATA_METAL_QSA_SCORE_T` | 开 / 关 | Mac | - | - |
| `STRATA_METAL_ROUTER_BF16` | 数字 | Mac | - | - |
| `STRATA_METAL_SAME_CB_SAMP` | 开 / 关 | Mac | - | - |
| `STRATA_METAL_STREAM_EMBD` | 数字 | Mac | - | - |
| `STRATA_METAL_SUFFIX` | 开 / 关 | Mac | - | - |
| `STRATA_METAL_TOPK_SPLIT` | 开 / 关 | Mac | - | - |
| `STRATA_METAL_VHEAD` | 开 / 关 | Mac | - | - |
| `STRATA_METAL_WRAP_PLE` | 开 / 关 | Mac | v0.2.16 | - |
| `STRATA_MLA_MMA` | 开 / 关 | NVIDIA 与 AMD | v0.2.25 | - |
| `STRATA_MMVQ_A2` | 数字 | Intel Arc | v0.2.16 | [INTEL.md](INTEL.md) |
| `STRATA_MMVQ_IL` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [MMVQ_IL_TABLE.md](../docs/MMVQ_IL_TABLE.md), [OLDER_GPUS.md](OLDER_GPUS.md), [README.md](../docs/bench-results/2026-10-07-v100-decode-kernels/README.md) |
| `STRATA_MMVQ_IL_SM80` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [MMVQ_IL_TABLE.md](../docs/MMVQ_IL_TABLE.md), [release-notes-0.2.7.md](../docs/release-notes-0.2.7.md) |
| `STRATA_MOE_SH9_KQP_WIDE` | 开 / 关 | NVIDIA | - | - |
| `STRATA_MOE_W64_TC` | 开 / 关 | NVIDIA 与 AMD | v0.2.29 | - |
| `STRATA_MTP_BATCH_F16` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | v0.2.16 | - |
| `STRATA_MTP_BATCH_RING` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | v0.2.16 | - |
| `STRATA_NAN_GUARD` | 数字 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_NO_DOT_X4` | 开 / 关 | CPU | v0.2.20 | - |
| `STRATA_NO_IQ512` | 开 / 关 | CPU | v0.2.16 | - |
| `STRATA_NO_KQ512` | 开 / 关 | CPU | v0.2.17 | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_NUMA_CARD` | 文本 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_NUMA_POOL` | 开 / 关 | NVIDIA 与 AMD、CPU | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [release-notes-0.2.2.md](../docs/release-notes-0.2.2.md) |
| `STRATA_NUMA_SPLIT` | 文本 | NVIDIA 与 AMD、CPU | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [release-notes-0.2.2.md](../docs/release-notes-0.2.2.md) |
| `STRATA_NVFP4_DOWN_SUB8` | 开 / 关 | NVIDIA 与 AMD | v0.2.29 | - |
| `STRATA_NVFP4_GU_SUB16` | 开 / 关 | NVIDIA 与 AMD | v0.2.29 | - |
| `STRATA_NV_CHUNK` | 开 / 关 | NVIDIA | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-12-25-community-rtx-4060-ti-qwen4-ad-q4-k-m/README.md) |
| `STRATA_PF_FUSED_IQ2X` | 文本 | AMD | v0.2.16 | - |
| `STRATA_PF_FUSED_KQ` | 文本 | NVIDIA 与 AMD | v0.2.16 | [DGX_SPARK_LINUX.md](DGX_SPARK_LINUX.md), [QUANTS.md](QUANTS.md), [STRIX_HALO.md](STRIX_HALO.md) |
| `STRATA_PF_FUSED_KQD` | 开 / 关 | NVIDIA 与 AMD | v0.2.28 | - |
| `STRATA_PF_FUSED_Q50` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_PF_FUSED_SM75_IQ` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_PF_FUSED_SM75_KQ` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_PF_KQ_GROUP` | 文本 | Intel Arc | v0.2.32 | [INTEL.md](INTEL.md) |
| `STRATA_PF_P1A_PLAIN` | 开 / 关 | NVIDIA 与 AMD | v0.2.19 | - |
| `STRATA_PF_PLAIN_FLOOR` | 文本 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_PF_S120_MID_ALL` | 开 / 关 | NVIDIA 与 AMD | v0.2.28 | - |
| `STRATA_PF_SHARE_OWN` | 文本 | NVIDIA 与 AMD | v0.2.16 | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_PF_SMALL_FUSED` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_PF_STAGED_FO` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [STRIX_HALO.md](STRIX_HALO.md) |
| `STRATA_PF_W16_CACHE_MIB` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_PF_W8A8_CACHE` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_PF_XMX` | 文本 | Intel Arc | v0.2.16 | [INTEL.md](INTEL.md), [release-notes-0.2.0.md](../docs/release-notes-0.2.0.md) |
| `STRATA_PIPELINE_ADAPT_ASYNC` | 数字 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_PLE_AUTO_MMAP` | 数字 | NVIDIA 与 AMD、Intel Arc | v0.2.16 | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PLE_DEDUP` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_PLE_FAST` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_PP_TWIN` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_PREFILL_CPU_SHARE_AUTO` | 文本 | NVIDIA 与 AMD | v0.2.17 | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_PREFILL_LOAN_WALK` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_PREFILL_STREAM_MIN` | 数字 | NVIDIA 与 AMD、Intel Arc | v0.2.16 | [AMD_HIP.md](AMD_HIP.md), [STRIX_HALO.md](STRIX_HALO.md), [README.md](../docs/bench-results/2026-10-09-community-strix-halo-laptop-70w/README.md) |
| `STRATA_PREFILL_TAIL_LOAN` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_PROMPT_ATTN_ESIMD` | 数字 | Intel Arc | v0.2.16 | [INTEL.md](INTEL.md) |
| `STRATA_PROMPT_ATTN_OLD` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | v0.2.16 | [NVIDIA_V100.md](NVIDIA_V100.md), [OLDER_GPUS.md](OLDER_GPUS.md), [README.md](../docs/bench-results/2026-10-03-v100-prompt-attn/README.md) |
| `STRATA_PROMPT_TOPK_SPLIT` | 开 / 关 | Mac | - | - |
| `STRATA_PROMPT_V7` | 开 / 关 | Mac | - | - |
| `STRATA_Q2_WARP` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_Q36_CHUNK` | 数字 | NVIDIA 与 AMD | v0.2.16 | [QWEN36.md](QWEN36.md) |
| `STRATA_Q36_KEEP_STAGING` | 开 / 关 | NVIDIA 与 AMD | v0.2.17 | - |
| `STRATA_Q4S_DEC_SG16` | 开 / 关 | Intel Arc | - | - |
| `STRATA_Q4S_I8_XMX` | 开 / 关 | Intel Arc | - | - |
| `STRATA_Q4S_PCIE_TIER` | 开 / 关 | NVIDIA 与 AMD | v0.2.32 | - |
| `STRATA_Q4S_SWAP_FILE` | 开 / 关 | NVIDIA 与 AMD | v0.2.32 | - |
| `STRATA_Q4S_TIER_LENT` | 开 / 关 | NVIDIA 与 AMD | v0.2.32 | - |
| `STRATA_Q4S_TIER_PCIE` | 开 / 关 | NVIDIA 与 AMD | v0.2.32 | [DETERMINISM.md](DETERMINISM.md) |
| `STRATA_Q4S_WMMA` | 开 / 关 | AMD | v0.2.33 | - |
| `STRATA_Q4S_XMX` | 开 / 关 | Intel Arc | v0.2.30 | - |
| `STRATA_Q4_ELASTIC_KEEP` | 开 / 关 | AMD | v0.2.28 | - |
| `STRATA_Q4_MOE_1PASS` | 数字 | Intel Arc | v0.2.28 | - |
| `STRATA_Q4_OPT` | 开 / 关 | NVIDIA 与 AMD | v0.2.26 | [AMD_HIP.md](AMD_HIP.md), [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_Q4_TIER_RESET` | 文本 | NVIDIA 与 AMD | - | - |
| `STRATA_Q8X` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_QFUSE_HC_LOCAL` | 文本 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_QSA_ATTN_FUSE` | 数字 | NVIDIA | - | - |
| `STRATA_QSA_DEC_FP16TC` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_QSA_EARLY_EXIT` | 数字 | NVIDIA 与 AMD、Intel Arc | v0.2.16 | - |
| `STRATA_QSA_FUSE_NR` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | - |
| `STRATA_QSA_INDEX_FUSE` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_QSA_SPLIT_FUSE_Q8` | 开 / 关 | NVIDIA 与 AMD | v0.2.32 | - |
| `STRATA_QWEN4_BMG_GREEDY_HEAD` | 开 / 关 | Intel Arc | - | - |
| `STRATA_R9700_Q4` | 文本 | NVIDIA 与 AMD | v0.2.32 | - |
| `STRATA_RDNA23_KEEP_PCIE` | 开 / 关 | NVIDIA 与 AMD | v0.2.29 | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_RDNA23_NO_I8_CPU` | 开 / 关 | NVIDIA 与 AMD | v0.2.29 | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_RDNA23_NO_MTP_SUB` | 开 / 关 | NVIDIA 与 AMD | v0.2.29 | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_RDNA23_NO_PF_SHARE` | 开 / 关 | NVIDIA 与 AMD | v0.2.29 | [AMD_HIP.md](AMD_HIP.md) |
| `STRATA_RDNA_KQ_ALL` | 开 / 关 | NVIDIA 与 AMD | v0.2.19 | - |
| `STRATA_REMOTE_SPIN` | 开 / 关 | NVIDIA、AMD、Intel Arc | v0.2.16 | - |
| `STRATA_RESIDENT_PIN` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [TROUBLESHOOTING.md](TROUBLESHOOTING.md), [UNSLOTH_Q4.md](UNSLOTH_Q4.md) |
| `STRATA_RING_BYTES` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-10-04-community-rtx-4080s-iq3s/README.md), [README.md](../docs/bench-results/2026-10-04-community-rx-6800-windows/README.md) |
| `STRATA_ROUTER_FUSE` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_S2_SWIGLU_Q8` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | v0.2.16 | - |
| `STRATA_SAMPLER_STREAM_CHAIN` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_SCORES_THREAD` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [AMD_HIP.md](AMD_HIP.md), [DETAILS.md](../docs/DETAILS.md), [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_SCORES_THREAD_F16` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_SELECT_OLD` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | v0.2.16 | - |
| `STRATA_SM120_FILL` | 开 / 关 | NVIDIA | - | [AI_REFERENCE.md](AI_REFERENCE.md), [DETAILS.md](../docs/DETAILS.md), [MODELS.md](MODELS.md) |
| `STRATA_SM120_PERF` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [README.md](../docs/bench-results/2026-12-03-community-rtx-5090-qwen4-35b-a3b/README.md) |
| `STRATA_SM121_PERF` | 数字 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [DGX_SPARK_LINUX.md](DGX_SPARK_LINUX.md) |
| `STRATA_SM60_PERF` | 文本 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [OLDER_GPUS.md](OLDER_GPUS.md), [release-notes-0.2.0.md](../docs/release-notes-0.2.0.md) |
| `STRATA_SM60_TABLE` | 数字 | NVIDIA 与 AMD | v0.2.16 | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_SM70_PERF` | 文本 | NVIDIA 与 AMD | v0.2.20 | [DETAILS.md](../docs/DETAILS.md), [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_SM75_PERF` | 文本 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_SM86_PERF` | 文本 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [release-notes-0.2.0.md](../docs/release-notes-0.2.0.md) |
| `STRATA_SPARSE_PDL_EARLY` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_SPEC_FIT` | 数字 | NVIDIA 与 AMD | - | - |
| `STRATA_SPILL_STREAM` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_SPLIT_CHUNK16K` | 数字 | NVIDIA 与 AMD | v0.2.16 | [MULTI_GPU.md](MULTI_GPU.md) |
| `STRATA_SPLIT_FEWER_PCT` | 数字 | NVIDIA 与 AMD | v0.2.21 | [MULTI_GPU.md](MULTI_GPU.md) |
| `STRATA_SPLIT_LEND_RESERVE` | 开 / 关 | NVIDIA 与 AMD | v0.2.22 | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SPLIT_OWN` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | v0.2.16 | [MULTI_GPU.md](MULTI_GPU.md), [README.md](../docs/bench-results/2026-10-02-community-2x5060ti/README.md), [README.md](../docs/bench-results/2026-10-06-community-2x-rx-7900-gre/README.md) |
| `STRATA_START_FAST` | 开 / 关 | NVIDIA 与 AMD | - | - |
| `STRATA_SUFFIX_DRAFT` | 数字 | AMD | - | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SWITCH_POINT` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_SYCL_BF16_DET` | 文本 | Intel Arc | v0.2.16 | - |
| `STRATA_SYCL_BMG_ROUTED_EXPERTS` | 开 / 关 | Intel Arc | v0.2.20 | [INTEL.md](INTEL.md) |
| `STRATA_SYCL_DENSE_Q8` | 开 / 关 | Intel Arc | v0.2.30 | - |
| `STRATA_SYCL_GDN_PREFILL_REG_QK` | 开 / 关 | Intel Arc | v0.2.16 | [INTEL.md](INTEL.md) |
| `STRATA_SYCL_IQ4_LOOKUP` | 数字 | Intel Arc | v0.2.16 | - |
| `STRATA_SYCL_IQ4_PAIR_REUSE` | 开 / 关 | Intel Arc | v0.2.16 | - |
| `STRATA_SYCL_IQ4_Q8_SPLIT` | 开 / 关 | Intel Arc | v0.2.16 | - |
| `STRATA_SYCL_Q2_WORD_EXPAND` | 开 / 关 | Intel Arc | v0.2.16 | - |
| `STRATA_SYCL_QSA_CHUNK_DOWN` | 开 / 关 | Intel Arc | v0.2.16 | [INTEL.md](INTEL.md) |
| `STRATA_SYCL_QSA_VALUE8_K8_VEC` | 开 / 关 | Intel Arc | v0.2.16 | - |
| `STRATA_SYCL_QWEN4_PROMPT_XMX` | 开 / 关 | Intel Arc | - | [INTEL.md](INTEL.md) |
| `STRATA_SYCL_VMM` | 开 / 关 | Intel Arc | v0.2.30 | - |
| `STRATA_SYSMAN_VRAM` | 开 / 关 | Intel Arc | - | - |
| `STRATA_TOPK_SAMPLE` | 数字 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md), [NVIDIA_V100.md](NVIDIA_V100.md) |
| `STRATA_TOPK_SPLIT` | 文本 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md) |
| `STRATA_TOPK_STREAM` | 开 / 关 | NVIDIA 与 AMD、Intel Arc | v0.2.16 | [AMD_HIP.md](AMD_HIP.md), [DETAILS.md](../docs/DETAILS.md), [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| `STRATA_TQ_STAGE` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [GYRO.md](GYRO.md), [release-notes-0.2.2.md](../docs/release-notes-0.2.2.md) |
| `STRATA_UMA` | 开 / 关 | Intel Arc | v0.2.20 | [INTEL.md](INTEL.md), [INTEL_ARC.md](INTEL_ARC.md) |
| `STRATA_UMA_LATE_MIB` | 数字 | NVIDIA 与 AMD | - | [STRIX_HALO.md](STRIX_HALO.md) |
| `STRATA_UMA_PIN_CAP` | 开 / 关 | AMD | v0.2.16 | [BATCHING.md](../docs/BATCHING.md) |
| `STRATA_UMA_PREFILL_BORROW` | 开 / 关 | Intel Arc | v0.2.30 | [INTEL.md](INTEL.md), [INTEL_ARC.md](INTEL_ARC.md) |
| `STRATA_UMA_RESERVE_GIB` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [release-notes-0.2.2.md](../docs/release-notes-0.2.2.md), [STRIX_HALO.md](STRIX_HALO.md) |
| `STRATA_W2_B70` | 开 / 关 | Intel Arc | - | - |
| `STRATA_WDDM_SHARED_RESERVE_MIB` | 开 / 关 | NVIDIA 与 AMD | v0.2.17 | - |
| `STRATA_WIN_L0_DIRECT_COPY` | 文本 | Intel Arc | v0.2.30 | [INTEL.md](INTEL.md) |
| `STRATA_XN_F16` | 开 / 关 | NVIDIA 与 AMD | v0.2.16 | [DETAILS.md](../docs/DETAILS.md) |

K-quant 并行开关（NVIDIA 上的 `STRATA_KQP_PARALLEL` 与 `STRATA_KQP_CUDA`）自 0.2.34 起默认开：适用于以宽窗口构建（其 BUILD.json 写明 `verify_max_t` 为 128 或以上）
且带有它所等待的引擎修复（其 BUILD.json 写明 `kqp_fix` 为 1 或以上；没有它的包得不到默认值）的引擎包上 Qwen4 的 K-quant GGUF 档位。在 NVIDIA 上，它们面向单聊天与多个聊天同时跑（RTX 30、RTX 40 或 RTX 50 级卡上，32 GB 以下的卡至多同时 32 个请求、32 GB 起 64 个（Control 里每级别一个设置）），且仅限 K-quant GGUF 档位（自行给 Compact / Balanced / Ultra 档位打开，可能在并行聊天启动时令引擎停摆，修复已在计划中），单聊天还会另得 `--lookup-max-t 12`。自行设置其中任何一个名字，
包括 `=0`，都会令默认值失效、也不追加任何东西。在宽包上把它们关掉是显式退出：此后回答与 0.2.33 在 12 行窗口下数值不同。`STRATA_LOOKUP_MAX_T=0` 会去掉查找窗口。
`STRATA_KQP_R9700` 仍是要你自己打开的开关：0.2.34 中默认关（R9700 上的发布检查没有通过）。
`STRATA_KQP_B70` 在 Windows Intel Arc Pro B70 上对 K-quant GGUF 档位默认开，仅在引擎包带有修复（`kqp_fix`）时。

## Ling-3.2-Air 选项（29）

这些是 `strata launch` 与设置的命令行选项和变量，不是引擎变量。这里的东西除非你要求都不开，
思考默认值（关）与内存层级（你说 `auto` 时为你的电脑挑选）除外。

| 选项 | 作用 | 种类 | 状态 |
|---|---|---|---|
| `--thinking on/off` | Ling-3.2-Air 回答前是否思考（reasoning_content）；默认关，一个请求可以要求另一边。它去运行配置键 `thinking`，不去引擎 | launcher-flag | 选择性开启 |
| `--tier auto/A/B/C` | 专家住在哪：auto 让 Strata 从显存、RAM 与磁盘里挑（引擎的 planner，strata_control/ling32_fit.py）；A 全在显存、B 卡 + RAM、C 卡 + RAM + SSD | launcher-flag | 默认 |
| `--vram-budget-gib N` | 给引擎至多用卡的 N GiB（默认：空闲的减去 600 MiB） | launcher-flag | 选择性开启 |
| `--ram-budget-gib N` | 让引擎至多持有 N GiB RAM（默认：可用 RAM 减去 6 GiB） | launcher-flag | 选择性开启 |
| `--turbo-ssd` | 更快、可能改变回答：tier C 里一旦内存覆盖了路由权重的足够部分，引擎跳过从 SSD 的冷专家读取；除非要求不开 | launcher-flag | 选择性开启 |
| `--cpu-coexec N` | N 个 CPU 线程处理不在卡上的专家；回答保持相同；除非要求不开 | launcher-flag | 选择性开启 |
| `--expert-skip LEVEL` | Ling-3.2-Air 专家跳过：medium = 引擎的 --skip-tau 0.05、更快（3090 上约 +9 到 10%）且略不精确（约 60 个词里 1 个不同）；除 Mac 的之外每个 Ling 引擎都提供（测量：Linux 的 3090 上 tier B +9 到 10%、Windows 的 RTX 5070 12 GB 上 tier C +9 到 11%）；除非要求不开；只在开启时写进保存的运行配置为 `--skip-tau 0.05`；桌面应用的 Ling 面板（Models 页与模型设置）有同样的选择，Expert skip Off / Medium，并写同样的对 | launcher-flag | 选择性开启 |
| `--expert-skip LEVEL (setup)` | Ling-3.2-Air 专家跳过：medium = 引擎的 --skip-tau 0.05、更快（3090 上约 +9 到 10%）且略不精确（约 60 个词里 1 个不同）；除 Mac 的之外每个 Ling 引擎都提供（测量：Linux 的 3090 上 tier B +9 到 10%、Windows 的 RTX 5070 12 GB 上 tier C +9 到 11%）；除非要求不开；只在开启时写进保存的运行配置为 `--skip-tau 0.05` | setup-flag | 选择性开启 |
| `--tier / --vram-budget-gib / --ram-budget-gib / --turbo-ssd / --cpu-coexec / --thinking` | 给 setup.py 的同样选项（首次安装把它们写进运行配置） | setup-flag | 选择性开启 |
| `--tier vram/hybrid/nvme` | 引擎自己对 tier A / B / C 的说法（strata-ling32 --tier）；只在人选了一个时传递 | engine-flag | 默认 |
| `--vram-budget-gib / --ram-budget-gib / --turbo-ssd / --cpu-coexec` | 只在给出时传给 strata-ling32 | engine-flag | 选择性开启 |
| `--map-experts` | 在放得下全部模型文件的统一内存电脑上就地映射模型文件（DGX Spark、Strix Halo）：之后的启动只需几秒 | engine-flag | 默认 |
| `--tc 16 --tc-moe 128 --graph --mla-kernel simt` | NVIDIA（CUDA）快路径，显式传递以便启动从不依赖可能移动的引擎默认值；引擎在 tier B 与 C 自己丢掉 --tc-moe 与 --graph。AMD 与 Mac 引擎得到自己的集合（下面的条目） | engine-flag | 默认 |
| `STRATA_LING32_SOURCE` | 持有 Ling-3.2-Air 文件的 base URL（作为部件持有的模型：parts+<base>；模型不发布；不内置任何东西） | env | 选择性开启 |
| `STRATA_LING32_SHOW` | 1 在模型列表里列出 Ling-3.2-Air、不带来源或文件（测试使用它）；发布本身是 data/ling32-sources.json 里 released 的那个词 | env | 研究 |
| `--vision on/off/gpu/cpu` | 图片：默认开（Vision 分片 Ling-3.2-Air-Vision.strata、869 MB，在下载集合里）；off 把分片排除；gpu / cpu 指名读图器的设备（引擎的 --vision-device）。24 GB 或更大的卡在卡上读（约 1.6 GiB 它的内存、空闲时释放），更小的在处理器上读（约 1 GiB RAM） | launcher-flag | 默认 |
| `--vision FILE` | 引擎读图片用的 Vision 分片；设置写它，引擎不说 images=1 时 serve 把它取出 | engine-flag | 默认 |
| `--vision-device auto/cpu/gpu` | 读图器在哪运行（auto：24 GiB 设备显存起的卡、以下用处理器）；只在给出 --vision gpu/cpu 时写 | engine-flag | 选择性开启 |
| `--vision-max-pixels N` | CPU 编码器后端上大图片被缩小到约 1 百万像素（约 1000 个嵌入）：CPU 编码器的成本随 patch 数的平方增长（M5 Max 上全 HD 照片约 24 s、12 MP 照片至多约 85 s；1 MP 约 6 s）。设置为计划的 CPU 编码器写它，serve 为 SYCL 与 --vision-device cpu 加上它（或当引擎的 --info --kv 行说 vision=cpu 时）；人给的值获胜。Mac 引擎现在在 GPU 上编码（全 HD 照片 2 s 而不是 22 s），所以 Mac 没有上限 | engine-flag | 默认 |
| `--probe-cap` | 设置在 Windows 集成 GPU（Strix Halo）上问一次：引擎分配 1 GiB 的块直到驱动拒绝并释放它们（几秒）；答案 gpu_alloc_cap_gib 是计划遵循的上限（卡预算 = min(free, cap - 4 GiB)、RAM 层级 = 可用 RAM - 9.5 GiB） | engine-flag | 默认 |
| `--mtp auto/on/off` | MTP sidecar（Ling-3.2-Air-MTP.strata、在默认下载集合里、MIT）：模型自己的 multi-token-prediction 层每步起草几个 token、模型一遍检查它们，所以回答相同。auto（默认）：引擎在启动时决定 sidecar 在这里是否划算（`--mtp-auto`）：整个模型在卡上或在一个内存池里时加载、tier C 从不、tier B 只在主机到设备链路 32 GB/s 或更快时（它测量链路）；状态行说明它选了哪个。12 GB 或更小的独显除外，那里文件占用专家池需要的空间：那里默认关、不下载、planner 不计入。`--mtp on` 强制它，`--mtp off` 总是关掉它 | launcher-flag | 默认 |
| `ling32_mtp (run config key)` | 运行配置里 sidecar 的路径；serve 由此在启动时做出 `--mtp FILE`（强制）或 `--mtp-auto FILE`（引擎决定）加 `--spec mtp --spec-adaptive`。不保留在参数里，因为 Control 把 `--mtp <folder>` 读作 Flash-Next 的草稿层 | launcher-flag | 默认 |
| `ling32_mtp_mode (run config key)` | sidecar 路径旁边的词：`auto`（引擎在启动时决定）或 `on`（强制）；没有路径 = 关 | launcher-flag | 默认 |
| `ling32_plan_tier (run config key)` | launcher 的计划给出的层级：`auto` 对不能自己决定的引擎做什么（它的 --info --kv 行里没有 mtp_auto=1）：sidecar 只在 tier A 或一个内存池上 | launcher-flag | 选择性开启 |
| `ling32_spec_block (run config key)` | 自适应 K 的上限（引擎的默认、测过的那个是 4） | launcher-flag | 选择性开启 |
| `--mtp FILE --spec mtp --spec-adaptive [--spec-block K]` | 引擎给 sidecar 的 flag，serve 只在文件在那里且引擎在 `--info FILE --kv` 里说 mtp=1 时于启动时写；INFO 然后说 spec=mtp、STAT 携带 spec_accept、tok_per_verify 与 spec_k | engine-flag | 默认 |
| `--mtp-auto FILE --spec mtp --spec-adaptive` | 引擎在它的内存计划之后决定 sidecar：tier A 或一个内存池加载它、tier C 从不、tier B 只在测得主机到设备链路 32 GB/s 或更快时（`tier store: host-to-device link moved N GB/s`）；serve 只在引擎于 `--info FILE --kv` 里说 mtp_auto=1 时写；serve 的 INFO 行然后携带 h2d_gbps 与 spec=off/mtp | engine-flag | 默认 |
| `--graph (AMD fast path)` | AMD（HIP、Windows 与 Linux）引擎除 --ctx 与 --chunk 外只得到 --graph：为 NVIDIA 调优的 --tc / --tc-moe / --mla-kernel 不重复，引擎自己对 AMD 的选择是测过的那个 | engine-flag | 默认 |
| `--mtp FILE --spec mtp (Mac)` | Metal 引擎自它的命令行对齐以来（L32-METAL f9fbc1d186）像 CUDA 与 HIP 的一样接受 MTP sidecar：--mtp FILE --spec mtp --spec-adaptive，只在它的 --info FILE --kv 说 mtp=1 时；Mac 把整个模型留在内存里：没有层级、没有图片 | engine-flag | 默认 |

## Qwen4-35B-A3B 选项（23）

这些是 `strata launch` 与设置的命令行选项和变量，不是引擎变量。这里的东西除非你要求都不开，
构建与 PLE 表（为你的电脑挑选）、图片与 MTP sidecar（默认开；`--mtp off` 与 `--vision off` 把它们排除）除外。
这里指名的引擎 flag 在引擎自己的列表最终确定之前是临时的。

| 选项 | 作用 | 种类 | 状态 |
|---|---|---|---|
| `--effort off/low/high/xhigh` | Qwen4-35B-A3B 回答前思考的多用力（reasoning_content）：high 是模型自己的默认；low 与 xhigh 更少与更多思考，off 立即回答。它去运行配置键 `effort`，并经 qwen4_family.EFFORT_TEMPLATE_VALUE 去配置的 reasoning_effort（不指名的请求的层级；请求自己的层级获胜）。不是引擎 flag | launcher-flag | 默认 |
| `--thinking on/off` | 对 Qwen4-35B-A3B 是 --effort 的旧式 on / off 词：on 是 high、off 是 off（strata_control/qwen4_family.py effort_of） | launcher-flag | 默认 |
| `--loop on/off` | 即将推出（不在本发布里：Loop 按模型来源与显卡品牌保持关闭，直到引擎支持落地，qwen4_family.LOOP_READY）。Qwen4-35B-A3B Loop 适配器（2 步）：Looped transformer 对每个词循环两次。性能会更慢，但回答质量更高、思考少得多（Loop 文件是 strata_dual_coda_loop_v1 配 bypass_effort_off：Effort 为 Off 时无效果）。仅 Strata 自己的构建。开启时下载 Loop 文件（Qwen4-35B-A3B-Loop.safetensors、147 MB）并计入内存计划；off 把它排除在下载与计划之外 | launcher-flag | 选择性开启 |
| `--ple q4/q8` | Qwen4-35B-A3B 的 PLE n-gram 表：Q4（Qwen4-35B-A3B-PLE-Q4.gguf、11.5 GB）或 Q8_0（21.8 GB、更精确）。不说时：strata_control/qwen4_fit.py 的匹配规则（RAM 也放得下时才 Q8_0） | launcher-flag | 默认 |
| `--model Compact/Balanced/Ultra/UD-Q4_K_XL` | Qwen4-35B-A3B 的构建：12 到 16 GB 卡用 Compact、24 GB 用 Balanced、32 GB 或更多用 Ultra（qwen4_fit.VRAM_BUILDS、一张表；Mac 或 Spark 池取放得下的最大者）；第四个构建 UD-Q4_K_XL 是 Unsloth 的 GGUF（社区支持、同一引擎、分片 2 持有 PLE 表所以不用 --ple），列在三个旁边、规则从不推荐它 | launcher-flag | 默认 |
| `--model GSQ-RCO-IQ2_S/GSQ-RCO-IQ3_XXS/GSQ-RCO-IQ3_S` | ISTA-DASLab 的 Qwen4-35B-A3B GSQ-RCO GGUF（每权重 2.75、3.25 与 3.50 比特；社区支持、同一引擎、规则从不推荐）：它们自己的草稿层是文件内的 blk.40 块（无下载、卡上 576 MiB）、分片 2 是 Q8_0 PLE 表；仅在引擎 0.1.76 或更新的 NVIDIA 与 AMD 卡上提供、Mac 与 Intel Arc 上隐藏；Control 的 --spec 3 不变（PR #8499 在一块 R9700 上测得 3 在 2、3、4 中最佳） | launcher-flag | 选择性开启 |
| `--mtp auto/on/off` | Qwen4-35B-A3B 的 MTP sidecar（Qwen4-35B-A3B-MTP.strata、375 MB、在默认下载集合里）：模型自己的 multi-token-prediction 层每步起草几个 token、模型一遍检查它们，所以回答相同。auto（默认）让引擎在启动时决定，on 强制它，off 把它排除 | launcher-flag | 默认 |
| `--vision on/off/gpu/cpu` | Qwen4-35B-A3B 的图片：默认开（Vision 分片 Qwen4-35B-A3B-Vision.strata、893 MB，在下载集合里）；off 把分片排除。仅在说 images=1 的引擎上（serve 不带读图器启动、否则说明） | launcher-flag | 默认 |
| `--vision FILE` | 引擎读图片用的 Qwen4-35B-A3B Vision 分片（flag 名在 qwen4_family.ENGINE_FILE_FLAGS、在 Q4-CORE 的 CORE-API.md 之前是临时的）；引擎不说 images=1 时 serve 把它取出 | engine-flag | 默认 |
| `--native FILE --ple-gguf FILE (engine)` | 引擎如何被交付 Qwen4-35B-A3B 模型（.strata）与它的 PLE 表（.gguf）：一张表、qwen4_family.ENGINE_FILE_FLAGS、在 Q4-CORE 的 CORE-API.md 之前是临时的 | engine-flag | 默认 |
| `--loop-adapter FILE --loop-passes 2 --loop-coda universal/compact (engine)` | 按模型来源与显卡品牌（qwen4_family.LOOP_READY：Strata 构建在 NVIDIA、AMD 与 Mac 上；Unsloth UD-Q4_K_XL 构建在 NVIDIA 与 Mac 上、AMD 即将到来）。Loop 文件、2 遍与 coda（仅 Compact 构建用 compact、Balanced、Ultra 与 UD-Q4_K_XL 用 universal）、绝不用 --loop-direct-t1（服务器自己的选项、由配置键做出）、在启动时由运行配置键 `qwen4_loop` 做出（仅 Loop 开启时；off 不传递任何东西） | engine-flag | 选择性开启 |
| `STRATA_QWEN4_SOURCE` | 持有 Qwen4-35B-A3B 文件的 base URL（手工设的来源优先；随附的列表是公开的 Hugging Face 仓库及其两个 ModelScope 副本 www.modelscope.ai 与 www.modelscope.cn，按下载来源设置的顺序排列；data/qwen4-sources.json 里自 0.2.26 起 `released` 为 true） | env | 选择性开启 |
| `STRATA_QWEN4_SHOW` | 1 在模型列表里列出 Qwen4-35B-A3B、不带来源或文件（测试与拥有者使用它）；发布本身是 data/qwen4-sources.json 里 released 的那个词 | env | 研究 |
| `qwen4_mtp (run config key)` | 运行配置里 sidecar 的路径；serve 由此在启动时做出引擎的 MTP flag（qwen4_family.mtp_engine_args）。不保留在参数里，因为 Control 把 `--mtp <folder>` 读作 Flash-Next 的草稿层 | launcher-flag | 默认 |
| `qwen4_mtp_mode (run config key)` | sidecar 路径旁边的词：auto（缺席时也是）或 on（强制）；没有路径 = 关 | launcher-flag | 默认 |
| `qwen4_loop (run config key)` | 在 qwen4_family.LOOP_READY 说可以的地方计数（Unsloth UD-Q4_K_XL 构建：NVIDIA 与 Mac；AMD 即将到来）。运行配置里 Loop 文件的路径，仅 Loop 开启时存在；serve 由此在启动时做出 `--loop-adapter FILE --loop-passes 2 --loop-coda C`（UD-Q4_K_XL 构建在 Loop 开启时也先不启动草稿层；服务器自己为 Effort Off 绕过 Loop） | launcher-flag | 选择性开启 |
| `effort (run config key)` | Qwen4-35B-A3B 的思考用力度（off / low / high / xhigh），launcher 把它写在 plain `thinking` 开关旁边；serve 把它变成配置的 reasoning_effort | launcher-flag | 默认 |
| `--effort off/low/high/xhigh (setup)` | 设置的 Qwen4-35B-A3B 思考用力度：写进运行配置键 `effort`（与旁边的 plain `thinking` 开关）；launcher 的 --effort 是同一设置 | setup-flag | 默认 |
| `--loop on/off (setup)` | 在 qwen4_family.LOOP_READY 说可以的地方计数（Unsloth UD-Q4_K_XL 构建：NVIDIA 与 Mac；AMD 即将到来）。设置的 Qwen4-35B-A3B Loop 选择：on 取 Qwen4-35B-A3B-Loop.safetensors（147 MB）并写运行配置键 `qwen4_loop` 与引擎的 loop flag（--loop-adapter、--loop-passes、--loop-coda）；off（默认）不取也不写任何东西 | setup-flag | 选择性开启 |
| `--ple q4/q8 (setup)` | 设置的 Qwen4-35B-A3B PLE 表选择（与 launcher 的 --ple 同一设置） | setup-flag | 默认 |
| `STRATA_QWEN4_ON_MAIN` | 0.2.34 已退役（所有者 2026-12-16：去掉 lite 引擎）。每个 Qwen4-35B-A3B .strata 层级（Compact / Balanced / Ultra）在每个后端上都跑在主 `strata` 引擎上，AMD 也是（每种卡类、单请求或多请求）；任何包都不带 strata-q4-lite，所以没有 0 可保留的东西、也没有 1 可选择的东西。没有代码读这个变量：Control 去掉了 qwen4_on_main_forced，应用去掉了它的开关（qwen4.mjs / qwen4.ts QWEN4_ON_MAIN_SWITCH）。仍指名 strata-q4-lite 的已保存运行配置会被转到主引擎一次（首次 Load、`strata models move-to-main` 或 `strata update`）。直到 0.2.33：在 AMD 上 1 把一个层级放上主引擎、0 保留 strata-q4-lite；在 NVIDIA、Intel Arc 与 Mac 上它自 0.2.32 起什么都不改。 | env | 已退役 |
| `STRATA_QWEN4_STRP_PROFILE` | 校准专家 profile（0.2.33）的关闭开关：CUDA GGUF 安装上 setup / `strata update` / Load 发布 terminal/data/qwen4_strp_ranks.bin 为 expert-profile-40x256.bin，并把未修改的 uniform profile（sha 2d2b771d...）迁移到它（golden top-1 / KL 持平或略好，会溢出的 12 GB 卡上解码 +4..+30%；回答在噪声级别变化）。这些命令运行的环境里设 STRATA_QWEN4_STRP_PROFILE=0（off / false / no 也算）：不发布也不迁移 profile（不存在时写 uniform profile），已发布的 profile 两个方向都从不触碰。SYCL / HIP / Metal 不受影响。仅 Python 侧：没有引擎代码读它。 | env | 回滚 |
| `STRATA_Q4_TAIL_EFFORT` | Qwen4 GGUF 上 effort_position=end 时，把 low/high/xhigh 思考用力度移到长文本提示词（>=8192 字符）的末尾，跨用力度变化保留提示词缓存（#10031） | env | 选择性开启 |
