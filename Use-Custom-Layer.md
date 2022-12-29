# Abstracts

NcnnDotNet supports to define custom layers on application side.
It means that developer needs not to define and write them in C++ code.

# Examples

````csharp
class YourCustomLayer : CustomLayer
{
    public YourCustomLayer()
    {
    }

    protected override unsafe int OnForward(Mat bottomBlob, Mat topBlob, Option opt)
    {
        // Do NOT dispose bottomBlob, topBlob and opt!!!
        return 0;
    }

}

private static YourCustomLayer YourCustomLayerCreator(IntPtr userData)
{
    return new YourCustomLayer();
}

using var net = new Net();
using var reg = new CustomLayerRegister("YourCustomLayer", YourCustomLayerCreator);
net.RegisterCustomLayer(reg);
````

# References

You can see the following examples uses custom layers.

* [MobileNetV2 SSD Lite](https://github.com/takuya-takeuchi/NcnnDotNet/blob/master/examples/MobileNetV2SSDLite/Program.cs)
* [YoloV5](https://github.com/takuya-takeuchi/NcnnDotNet/blob/master/examples/YoloV5/Program.cs)
* [YoloX](https://github.com/takuya-takeuchi/NcnnDotNet/blob/develop/examples/YoloX/Program.cs)