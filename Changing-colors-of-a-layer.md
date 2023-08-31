# Changing the default layer color
## Changing the default color to red
1. Control click on the layer you want to modify. This will bring up the 'Source', 'Rendering' and Annotations tools on the right side of the window.
1. Go to the 'Rendering' tab.
1. In the 'Shader' text box, delete everything and paste all this code in:
<pre>
#uicontrol invlerp normalized  (range=[0,5000])
#uicontrol float gamma slider(min=0.05, max=2.5, default=1.0, step=0.05)
#uicontrol bool colour checkbox(default=true)


  void main() {
    float pix =  normalized();
    pix = pow(pix,gamma);

    if (colour) {
       emitRGB(vec3(pix,0,0));
    } else {
      emitGrayscale(pix) ;
    }

}

</pre>

## Changing the default color to green
1. Control click on the layer you want to modify. This will bring up the 'Source', 'Rendering' and Annotations tools on the right side of the window.
1. Go to the 'Rendering' tab.
1. In the 'Shader' text box, delete everything and paste all this code in:
<pre>
#uicontrol invlerp normalized  (range=[0,15000])
#uicontrol float gamma slider(min=0.05, max=2.5, default=1.0, step=0.05)
#uicontrol bool colour checkbox(default=true)

  void main() {
    float pix =  normalized();
    pix = pow(pix,gamma);

    if (colour){
       emitRGB(vec3(0, (pix),0));
    } else {
      emitGrayscale(pix) ;
    }

</pre>
1. The new histogram should redraw below and you can modify the sliders or other controls.