In Pycharm parameters can be given to a script by clicking: ```Run```, ```Run...```,  ```Edit Configurations```, and ```Script parameters```.

### Full Transfer
Use ```neural_style.py```. If ```initial``` is not specified, noise is used to begin the optimization. ```semantic-transfer``` has to be set to ```False```.

```
python neural_style.py --semantic-transfer False \
 --content ./content/cat.jpg \
 --initial ./content/cat.jpg \
 --style ./style/rain_princess.jpg \
 --output ./output/cat.png
```

### Semantic Transfer
Use ```neural_style.py```. ```semantic-transfer``` has be set to ```True``` . ```semantic-styles``` represents the style images that has to be applied. If ```initial``` is not specified, noise is used to begin the optimization. ```mask``` represents the segmentation mask. Set ```gradient-capping``` to ```True``` to combine it with guided Gram matrices. When using gradient capping, specify which objects it is applied to with ```capped_objs```. ```1``` means apply, ```0``` means do not apply gradient capping. 

```
python neural_style.py --semantic-transfer True \
 --content ./content/cat.jpg \
 --initial ./content/cat.jpg \
 --semantic-styles ./style/rain_princess.jpg ./style/wave.jpg ./style/ashville.jpg \
 --mask ./mask/cat3.mat
 --gradient-capping True \
 --capped_objs 1 0 0 \
 --auto-tuning True \
 --erosion False \
 --output ./output/cat.png
```

#### Note about ```semantic-styles``` and ```mask``` 
- ```mask```  is a  ```.mat```  file. Use the given script to convert segmentation masks to ```.mat```.
- Each different number in ```mask``` correspond to 1 semantic region.
- The number of input style has be equalled to the number of semantic regions in the content image.
- The order of input style images determines which style is applied to which region in the content image. Ex: input style: style1, style2, style3. mask [m1, m2, m3]. Then: style1 is applied to m1, style2 is applied to m2 and style
3 is applied to m3.
- The method works for content images with more than 2 regions.

#### Note about ```gradient-capping``` and ```capped_objs```
 - The segmentation masks used in this project are from [COCO](http://cocodataset.org/).
 - The more acurate the segmentation masks are, the best the results are.
 - You might need to increase ```tv-weight``` to smooth transition between objects when using gradient capping.
 
 #### Note about ```erosion``` 
  - Erosion / dilation can improve the results.
  - It can be combined with Gradient capping.
  - In current implementation, only erosion on all the guidance channels was implemented (cross-shaped structuring element, connectivity 1). More about erosion in [Controlling Perceptual Factors in Neural Style Transfer](https://arxiv.org/abs/1611.07865).
  
  #### Note about ```auto-tuning``` 
   - Idea behind: each style should contribute equally
   - Compute style weight using pixel ratio of associated region
 
## Acknowledgements
- Guided Gram Matrices is based on Gatys' paper [Controlling Perceptual Factors in Neural Style Transfer](https://arxiv.org/abs/1611.07865)
- Our implementation is borrows heavily from [anishathalye/neural-style](https://github.com/anishathalye/neural-style)
- Greats tips to obtain good results from [titu1994/Neural-Style-Transfer](https://github.com/titu1994/Neural-Style-Transfer)
- Some formatting was borrowed from [jcjohnson/fast-neural-style](https://github.com/jcjohnson/fast-neural-style)
