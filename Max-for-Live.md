Together with the [Bridge Plugin](https://github.com/adzialocha/osc-js/wiki/PureData-&-MaxMSP) and a special *Max for live* component it is possible to receive OSC data from browser applications (for example from the internet) and use it to change parameters in your Ableton Live project.

This component consists of a simple [udpreceive] object which then passes over the data to one of the `Live API` objects in Max/MSP.

Please read more about the `Live API` [here](https://docs.cycling74.com/max5/refpages/m4l-ref/m4l_live_api_overview.html) or check out this [tutorial](https://help.ableton.com/hc/en-us/articles/209071389-Controlling-Live-with-Max-for-Live-Lesson-1).