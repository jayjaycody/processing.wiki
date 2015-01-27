##Processing Revisited
> Welcome to the ICM pt2 : Intermediate Processing wiki

_________________________

###Tricks and Hacks
#####blending movies:
Anything you can do with a PImage you can do with a Movie or Capture object.  However, it can be tricky if the movie or capture object is continuously updating it does you no good to write to it.  So in these cases it's often most convenient to just grab a copy of a frame.  For example.

```
PImage frame1 = movie1.get();
PImage frame2 = movie2.get();
```

then you can blend frame1 and frame2 however you want.
Dan

