Maps current GitHub Actions runner labels to new ARC runner labels.

Workflows name their ARC pods directly, and map_ec2_to_arc.py, the only reader of runner_mapping in .github/arc.yaml, was removed in https://github.com/pytorch/pytorch/pull/198706. That PR kept the mapping as a reference for the EC2 correspondence, but it is no longer needed, so documenting the EC2 mapping here.

## Label format

```text
{os}-[b]{arch}{vendor}{features}-{vcpu}-{memory}[-{gpu_type}[-{gpu_count}]]
```

## Fields

| Field | Description |
|---|---|
| `os` | `l` = Linux, `w` = Windows, `m` = MacOS |
| `b` | Optional bare-metal instance |
| `arch` | `x86` = x86_64, `arm64` = AArch64 |
| `vendor` | `i` = Intel, `a` = AMD, `g2`/`g3`/`g4` = Graviton gen |
| `features` | x86 only: `avx2`, `avx512`, `amx` |
| `vcpu` | vCPU count |
| `memory` | RAM in GiB |
| `gpu_type` | Optional: `t4`, `a10g`, `l4` |
| `gpu_count` | Optional, omitted when 1 |

> Entries marked `# upgraded` had no exact ARC equivalent and were mapped to the next larger available runner.

## Runner mapping

### x86 CPU — Intel AVX-512 (c5, c7i families)

| Current label | ARC label | Instance |
|---|---|---|
| `linux.large` | `l-x86iavx512-2-4` | c5.large |
| `linux.2xlarge` | `l-x86iavx512-8-64` | c5.2xlarge |
| `linux.c7i.2xlarge` | `l-x86iavx512-8-64` | c7i.2xlarge |
| `linux.4xlarge` | `l-x86iavx512-16-128` | c5.4xlarge |
| `linux.c7i.4xlarge` | `l-x86iavx512-16-128` | c7i.4xlarge |
| `linux.12xlarge` | `l-x86iavx512-48-384` | c5.12xlarge |
| `linux.c7i.12xlarge` | `l-x86iavx512-48-384` | c7i.12xlarge |
| `linux.24xl.spr-metal` | `l-bx86iamx-92-167` | c7i.metal-24xl |

### x86 CPU — Intel AMX (m7i-flex family)

| Current label | ARC label | Instance |
|---|---|---|
| `linux.2xlarge.amx` | `l-x86iamx-8-64` | m7i-flex.2xlarge |
| `linux.8xlarge.amx` | `l-x86iamx-32-128` | m7i-flex.8xlarge |

### x86 CPU — Intel AVX2 (m4 family)

| Current label | ARC label | Instance |
|---|---|---|
| `linux.2xlarge.avx2` | `l-x86iavx2-8-32` | m4.2xlarge |
| `linux.10xlarge.avx2` | `l-x86iavx2-40-160` | m4.10xlarge |

### x86 CPU — Memory-optimized (r5, r7i families)

| Current label | ARC label | Instance |
|---|---|---|
| `linux.r7i.2xlarge` | `l-x86iavx512-8-64` | r7i.2xlarge |
| `linux.r7i.4xlarge` | `l-x86iavx512-16-128` | r7i.4xlarge |
| `linux.4xlarge.memory` | `l-x86iavx512-16-128` | r5.4xlarge |
| `linux.8xlarge.memory` | `l-x86iavx512-32-256` | r5.8xlarge |
| `linux.12xlarge.memory` | `l-x86iavx512-48-384` | r5.12xlarge |
| `linux.24xlarge.memory` | `l-x86iavx512-94-768` | r5.24xlarge |

### x86 CPU — AMD (m6a, m7a families)

| Current label | ARC label | Instance |
|---|---|---|
| `linux.24xlarge.amd` | `l-x86aavx512-125-463` | m7a.24xlarge |

### x86 GPU — T4 (g4dn family)

| Current label | ARC label | Instance |
|---|---|---|
| `linux.g4dn.4xlarge.nvidia.gpu` | `l-x86iavx512-29-115-t4` | g4dn.4xlarge |
| `linux.g4dn.12xlarge.nvidia.gpu` | `l-x86iavx512-45-172-t4-4` | g4dn.12xlarge |
| `linux.g4dn.metal.nvidia.gpu` | `l-bx86iavx512-94-344-t4-8` | g4dn.metal |

### x86 GPU — A10G (g5 family)

| Current label | ARC label | Instance |
|---|---|---|
| `linux.g5.4xlarge.nvidia.gpu` | `l-x86aavx2-11-41-a10g` | g5.4xlarge |
| `linux.g5.12xlarge.nvidia.gpu` | `l-x86aavx2-45-167-a10g-4` | g5.12xlarge |
| `linux.g5.48xlarge.nvidia.gpu` | `l-x86aavx2-189-704-a10g-8` | g5.48xlarge |

### x86 GPU — L4 (g6 family)

| Current label | ARC label | Instance |
|---|---|---|
| `linux.g6.4xlarge.experimental.nvidia.gpu` | `l-x86aavx2-11-41-l4` | g6.4xlarge |
| `linux.g6.12xlarge.nvidia.gpu` | `l-x86aavx2-45-172-l4-4` | g6.12xlarge |

### ARM64 — Graviton

| Current label | ARC label | Instance |
|---|---|---|
| `linux.arm64.2xlarge` | `l-arm64g2-6-32` | t4g.2xlarge |
| `linux.arm64.2xlarge.ephemeral` | `l-arm64g2-6-32` | t4g.2xlarge |
| `linux.arm64.m7g.4xlarge` | `l-arm64g3-16-62` | m7g.4xlarge |
| `linux.arm64.m8g.4xlarge` | `l-arm64g4-16-62` | m8g.4xlarge |
| `linux.arm64.r7g.12xlarge.memory` | `l-arm64g3-61-463` | r7g.12xlarge |
| `linux.arm64.m7g.metal` | `l-barm64g3-62-226` | m7g.metal |
| `linux.arm64.m8g.metal-24xl` | `l-barm64g4-94-344` | m8g.24xlarge (dedicated) |

### x86 GPU — A100 (p4de family)

| Current label | ARC label | Notes |
|---|---|---|
| `linux.aws.a100` | `l-x86iavx512-11-125-a100` | 1 GPU |

### x86 GPU — H100 (p5 family)

| Current label | ARC label | Notes |
|---|---|---|
| `linux.aws.h100` | `l-x86iamx-22-225-h100` | 1 GPU |
| `linux.aws.h100.4` | `l-x86iamx-88-900-h100-4` | 4 GPUs |
| `linux.aws.h100.8` | `l-bx86iamx-176-1800-h100-8` | 8 GPUs (bare metal) |

### Partner hardwares

> No B200 capacity on OSDC.

| Current label | ARC label |
|---|---|
| `linux.dgx.b200` | `linux.dgx.b200` |
| `linux.dgx.b200.8` | `linux.dgx.b200.8` |
| `linux.idc.xpu` | `linux.idc.xpu` |
| `linux.client.xpu` | `linux.client.xpu` |
| `linux.google.tpuv7x.1` | `linux.google.tpuv7x.1` |
| `linux.rocm.gpu.2` | `linux.rocm.gpu.2` |
| `linux.rocm.gpu.mi210.1` | `linux.rocm.gpu.mi210.1` |
| `linux.rocm.gpu.mi210.2` | `linux.rocm.gpu.mi210.2` |
| `linux.rocm.gpu.mi300.1` | `linux.rocm.gpu.mi300.1` |
| `linux.rocm.gpu.mi300.2` | `linux.rocm.gpu.mi300.2` |
| `linux.rocm.gpu.mi300.4` | `linux.rocm.gpu.mi300.4` |
| `linux.rocm.gpu.gfx950.1` | `linux.rocm.gpu.gfx950.1` |
| `linux.rocm.gpu.gfx950.2` | `linux.rocm.gpu.gfx950.2` |
| `linux.rocm.gpu.gfx950.4` | `linux.rocm.gpu.gfx950.4` |

### Unmapped entry

- `amd-dpx`