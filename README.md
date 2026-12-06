本项目来自于 ComfyUI_HunyuanFoley_fast， https://github.com/juntaosun/ComfyUI_HunyuanFoley_fast, 由于该项目删库了，且在新版本的comfyui上需要fix，故本项目就是一个修改版。

Update: Now work for comfyui 0.47.0

ComfyUI wrapper for **Tencent HunyuanVideo-Foley**.  

![项目截图](./images/image1.jpg)

## Supports two models (options are public):   
> Now you can switch models at will.  

(1) hunyuanvideo_foley.pth and config.yaml   
(2) hunyuanvideo_foley_xl.pth and config_xl.yaml （Low VRAM）  


## Example workflow:    
    example_workflows/New-Workflow-Hunyuanfoley.json  
---

## Models

Get the files from the official release: **[HunyuanVideo-Foley on Hugging Face](https://huggingface.co/tencent/HunyuanVideo-Foley/tree/main)**

Place all HunyuanVideo-Foley weights and `config.yaml` in one folder named `hunyuanfoley`:

```text
ComfyUI/models/hunyuanfoley/
├─ hunyuanvideo_foley.pth or hunyuanvideo_foley_xl.pth   
├─ vae_128d_48k.pth
├─ synchformer_state_dict.pth
└─ config.yaml or config_xl.yaml  

```

Download other required models:  
https://huggingface.co/google/siglip2-base-patch16-512   
https://huggingface.co/laion/larger_clap_general  


```text
ComfyUI/models/hunyuanfoley/
└─ google/siglip2-base-patch16-512
└─ laion/larger_clap_general
```

## 致谢：Optimized based on the following repositories, thank you !  
> Fork by https://github.com/aistudynow/Comfyui-HunyuanFoley  
> Fork by https://github.com/juntaosun/ComfyUI_HunyuanFoley_fast

Used by Comfy Registry https://comfyregistry.org


