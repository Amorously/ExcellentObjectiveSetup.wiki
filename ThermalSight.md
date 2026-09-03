Override shader settings for custom thermal sights.

# Template
```json
{
  "ID": 0,
  "Definition": {
    "OffAimPixelZoom": 1,
    "Shader": {
      "DistanceFalloff": 0.01,
      "FogFalloff": 0.1,
      "PixelZoom": 0.8,
      "AspectRatioAdjust": 1,
      "DistortionCenter": 0.5,
      "DistortionScale": 1,
      "DistortionSpeed": 1,
      "DistortionSignalSpeed": 0.025,
      "DistortionMin": 0.01,
      "DistortionMax": 0.4,
      "AmbientTemperature": 0.15,
      "BackgroundTemperature": 0.05,
      "AlbedoColorFactor": 0.5,
      "AmbientColorFactor": 5,
      "OcclusionHeat": 0.5,
      "BodyOcclusionHeat": 2.5,
      "ScreenIntensity": 0.2,
      "OffAngleFade": 0.95,
      "Noise": 0.1,
      "MinShadowEnemyDistortion": 0.2,
      "MaxShadowEnemyDistortion": 1,
      "DistortionSignalSpeedShadowEnemies": 1,
      "ShadowEnemyFresnel": 10,
      "ShadowEnemyHeat": 0.1,
      "ReticuleColorA": "#FFFFFFFF",
      "ReticuleColorB": "#FFFFFFFF",
      "ReticuleColorC": "#FFFFFFFF",
      "SightDirt": 0,
      "LitGlass": false,
      "ClipBorders": true,
      "AxisX": {
        "x": 0,
        "y": 0,
        "z": 0,
        "w": 0
      },
      "AxisY": {
        "x": 0,
        "y": 0,
        "z": 0,
        "w": 0
      },
      "AxisZ": {
        "x": 0,
        "y": 0,
        "z": 0,
        "w": 0
      },
      "Flip": true,
      "Distance1": 100,
      "Distance2": 66,
      "Distance3": 33,
      "Size1": 1,
      "Size2": 1,
      "Size3": 1,
      "Zeroing": 0
    }
  }
}
```

These fields are identical to the shader settings used for thermal sights. Use at your own risk, I don't know what each field does. 

# Data
**ID**\
PersistentID of the PlayerOfflineGearDB.\
IMPORTANT: You need to append `_t` to the end of the name field for EOS to recognize the block. Idfk why it was setup that way maybe I should remove that?