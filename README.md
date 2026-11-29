## :droplet: About
This project is aimed at fixing the broken leaked blobulator code and bringing it into the form such as it was before the 2010 refactoring for Portal 2. I have already fixed most of the code, but there are still some shortcomings (see the table). If you have found any bug, crash or something similar, do not hesitate to write about it in the ["Issues"](https://github.com/dreadcraftteam/Blobulator-Fixed/issues) section, and I will also be very glad if you help with fixing the code through the ["Pull requests"](https://github.com/dreadcraftteam/Blobulator-Fixed/pulls) section.

## :chart_with_upwards_trend: Current Progress
Next comes a table that shows the current information about the readiness of individual parts of blobulator.

**Renderers and Caches**:
| Feature | Status |
| ---- | ------ |
| ImpRenderer | ✔️ |
| ImpTiler | ✔️ |
| ImpParticle | ✔️ |
| HashRenderer | ✔️ |
| HashParticleCache | ✔️ |
| InfHashRenderer | ~janky |
| InfHashParticleCache | ~janky |
| MCParticleCache | ✔️ |
| MCRenderer | ✔️ |
| ProjectingParticleCache | ✔️ |
| SideProjectingParticleCache | ✔️ |
| SweepRenderer | ✔️ |
| Syncro | not tested |
| VolumetricParticleCache | ❌ |
| VolumetricSweepRenderer | ❌ |

**Vertex buffers**:
| Buffer | Status |
| ---- | ------ |
| IndexTriStripVertexBuffer | ✔️ |
| IndexTriVertexBuffer | ✔️ |
| MTIndexTriVertexBuffer | ❌ |
| SortedIndexTriVertexBuffer | ✔️ |
| TriStripVertexBuffer | ✔️ |

**Supported engines:**
| Engine | Status |
| ---- | ------ |
| Alien Swarm | ✔️ |
| Source 2013 (TF2 branch) | ✔️ (partially, lighting is broken) |

For more information, see `Implicit/ImpDefines.h`!

## :hammer: How to install
If you want to add blobulator to your Source Engine mod, read this: [INSTALL.md](https://github.com/dreadcraftteam/Blobulator-Fixed/blob/main/INSTALL.md)