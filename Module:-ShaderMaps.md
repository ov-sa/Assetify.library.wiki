## ━ How to setup clump maps?
##### • Supported Asset-Packs: Character, Vehicle

1. Configure your shader-maps' `clump` sub config as below structured.
2. All clump related shader-maps should be under `files/assets/assetType/assetName/map/clump/`.
```json
"shaderMaps": {
    "clump": {
        "yourTextureName1": [
            "clump/upper/tshirt/1.jpg",
            "clump/upper/tshirt/2.jpg",
            "clump/upper/tshirt/3.jpg",
            "clump/upper/tshirt/4.jpg",
            "clump/upper/tshirt/5.jpg",
            "clump/upper/tshirt/6.jpg",
            "clump/upper/tshirt/7.jpg",
            "clump/upper/tshirt/8.jpg",
            "clump/upper/tshirt/9.jpg",
            "clump/upper/tshirt/10.jpg",
            "clump/upper/tshirt/11.jpg",
            "clump/upper/tshirt/12.jpg",
            "clump/upper/tshirt/13.jpg"
        ],
        "yourTextureName2": [
            "clump/upper/hoody/1.jpg",
            "clump/upper/hoody/2.jpg",
            "clump/upper/hoody/3.jpg",
            "clump/upper/hoody/4.jpg",
            "clump/upper/hoody/5.jpg",
            "clump/upper/hoody/6.jpg",
            "clump/upper/hoody/7.jpg",
            "clump/upper/hoody/8.jpg",
            "clump/upper/hoody/9.jpg",
            "clump/upper/hoody/10.jpg",
            "clump/upper/hoody/11.jpg",
            "clump/upper/hoody/12.jpg",
            "clump/upper/hoody/13.jpg",
            "clump/upper/hoody/14.jpg",
            "clump/upper/hoody/15.jpg",
            "clump/upper/hoody/16.jpg",
            "clump/upper/hoody/17.jpg",
            "clump/upper/hoody/18.jpg",
            "clump/upper/hoody/19.jpg",
            "clump/upper/hoody/20.jpg"
        ],
        "yourTextureName3": [
            "clump/lower/trouser/1.png"
        ],
        "yourTextureName4": [
            "clump/lower/pant/1.jpg",
            "clump/lower/pant/2.jpg",
            "clump/lower/pant/3.jpg",
            "clump/lower/pant/4.jpg",
            "clump/lower/pant/5.jpg",
            "clump/lower/pant/6.jpg",
            "clump/lower/pant/7.jpg",
            "clump/lower/pant/8.jpg",
            "clump/lower/pant/9.jpg",
            "clump/lower/pant/10.jpg"
        ],
        "yourTextureName5": [
            "clump/shoes/sneakers/1.png",
            "clump/shoes/sneakers/2.png"
        ]
    }
}
```
![image](https://user-images.githubusercontent.com/48655846/157440912-19293791-7c71-49d4-9e58-97529cbeb8b6.png)

## ━ How to setup control/bump maps?
##### • Supported Asset-Packs: All

1. Configure your shader-maps' `control` sub config as below structured.
2. Incase if you are using multiple control maps per asset texture, layering follows the top->bottom direction.
3. Its optional to use omit/use any channel you want to use per control [`red`, `green`, `blue`].
4. Bump for specified channel/control should be attached under `bump`
5. All control/bump related shader-maps should be under `files/assets/assetType/assetName/map/control/`.
```json
"shaderMaps": {
    "control": {
        "yourTextureName1": [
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
