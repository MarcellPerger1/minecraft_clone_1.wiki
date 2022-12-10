# Configs
## Where you can easily customize stuff
- You can customize stuff by altering the configs in the `configs/` folder.
- To edit the current config, edit the `config.json` config file.
- To edit the base config with all the default values, edit the `default.json` file. This file initially contains sensible defaults for all config values.
- All of the configs are written in json
## What you can customize

### Root config
| Key          | Type               | Description | Status |
| ------------ | ------------------ | ----------- | ------ |
| ` `          | `Config`           | The root.toplevel config. Everything else is directly or indirectly a sub-key of this |
| `bgColor`    | `RGBA_float`       | Background color |
| `checkError` | `boolean`          | Check WebGL errors at runtime? | :warning: Deprecated :warning: |
| `generation` | [`GenerationConfig`](#generationconfig) | World Generation |
| `controls`   | `ControlsConfig`   | Controls | |
| `player`     | `PlayerConfig`     | Player configs (Has stuff that affects gameplay) | |
| `shader`     | `ShaderConfig`     | Shader | :exclamation: Internal |
| `atlas`      | `AtlasConfig`      | Texture Atlas | :exclamation: Internal |

### `GenerationConfig`
| Key          | Type               | Description | Status |
| ------------ | ------------------ | ----------- | ------ |
| `seed` | `number \| string` | Seed | |
| `isTestWorld` | `boolean` | Generate a test world with all blocks in the game in a flat surface? | |
| `wSize` | `Vec3<int>` | World size | |
| `chunkSize` | `Vec3<int>` | Chunk size | |
| `nTrees` | `int` | Number of trees in world | |
| `treeRadius` | `Vec2<int>` | Radius of each tree in which to avoid placing other trees |
| `treeCollideAction` | [`TreeCollideAction`](#treecollideaction) | What to do about trees being placed within `treeRadius` of each other |
| `baseTerrain` | [`NoiseConfig`](#noiseconfig) | Base terrain noise: Defines shape of terrain height |
| `stoneOffset` | [`NoiseConfig`](#noiseconfig) | Stone offset noise: Defines offset of stone level compared to base terrain |

#### `NoiseConfig`
| Key | Type | Description | Status |
| --- | ---- | ----------- | ------ |
| `nScale` | `Vec3<float>` | How much to enlarge the noise in each direction |
| `octaveMult` | `Vec3<float>` | The multiplier from each octave/layer to the next |
| `layers` | `int` | How many layer/octaves to use |
| `nMedian` | `float \| 'auto'` | Median value of the noise. |

#### `TreeCollideAction`
Possible values:
| Value     | Description |
| --------- | ----------- |
| `'place'` | Place the tree anyway |
| `'skip'`  | Don't place the tree |
| `'avoid'` | Avoid placing tree in the `treeCollideRadius`; try and find unoccupied place to place tree |