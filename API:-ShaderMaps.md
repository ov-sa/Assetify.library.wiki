## ━ How to setup control/bump maps?

1. Configure your shader-maps' `control` sub config as below structured.
2. Incase if you are using multiple control maps per asset texture, layering follows the top->bottom direction.
3. Its optional to use omit/use any channel you want to use per control [`red`, `green`, `blue`].
4. Bump for specified channel/control should be attached under `bump`
5. All control/bump related shader-maps should be under `files/assets/assetType/assetName/map/control/`.
```json
"shaderMaps": {
    "control": {
        "yourTextureName": [
            {
                "control": "control/yourTextureName/road/control.png",
                "bump": "control/yourTextureName/road/bump.png",
                "red": {"map": "control/texture/grass/2/albedo.jpg", "bump": "control/texture/grass/2/bump.jpg", "scale": 600}
            },
            {
                "bump": "control/yourTextureName/bump.jpg",
                "red": {"map": "control/texture/sand/1/albedo_50a.png", "scale": 600},
                "green": {"map": "control/texture/grass/1/albedo.jpg", "bump": "control/texture/grass/1/bump.jpg", "scale": 600},
                "blue": {"map": "control/texture/sand/1/albedo_50a.png", "scale": 600}
            }
        ]
    }
}
```
![image](https://user-images.githubusercontent.com/48655846/157406479-73c978f5-7cd7-4a76-bd68-8b1d385f171d.png)
