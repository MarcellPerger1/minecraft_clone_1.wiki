# Configs
## Where you can easily customize stuff
- You can customize stuff by altering the configs in the `configs/` folder.
- To edit the current config, edit the `config.json` config file.
- To edit the base config with all the default values, edit the `default.json` file. This file initially contains sensible defaults for all config values.
- All of the configs are written in json
## What you can customize

### Root Configs
| Full key | Description | Extra info |
| -------- | ----------- | ---------- | 
| ` ` | The toplevel/root config | |
#### Values/Sub-keys:
| Name | Key | Type | Extra notes |
| ---- | --- | ---- | ----------- |
| Background color | `bgColor` | `RGBA_float` | |
| Check error | `checkError` | `boolean` | :warning: Deprecated!!! :warning: |
| World Generation | `generation` | `GenerationConfig` | |
| Controls | `controls` | `ControlsConfig` | |
| Player configs | `player` | `PlayerConfig` | Has stuff that affects gameplay |
| Shader | `shader` | `ShaderConfig` | :exclamation: Internal |
| Texture Atlas | `atlas` | `AtlasConfig` | :exclamation: Internal |

### World generation configs
| Full key | Description | Extra info |
| -------- | ----------- | ---------- | 
| `generation` | World generation | |
#### Values/Sub-keys
| Name | Key | Type | Extra notes |
| ---- | --- | ---- | ----------- |
| Seed | `seed` | `number \| string` | |
| Is Test World ? | `isTestWorld` | `boolean` | Display a test world with all blocks in a flat surface? |
| World size | `wSize` | `Vec3` | |
| Base terrain noise | `baseTerrain` | `NoiseConfig` | Defines shape of terrain height |
| Stone offset noise | `stoneOffset` | `NoiseConfig` | Defines offset of stone level compared to base terrain |



