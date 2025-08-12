# Course Template
  
## Template Scene
A template scene for creating a course can be found here.  
## Metadata File
Loading a course in OSG requires a metadata file that defines all of the course properties including:
- Tee boxes
- Terrain type mapping 
- Par
- Hole locations  
 
You can find an example metadata file [here](https://github.com/jhauck2/OpenShotGolf/blob/main/Courses/UserCourses/metadata_example.json)  

### Tee Colors
This section of the metadata file defines the different tee boxes available for the user to select. You can theoretically define any number of tee boxes with any naming convention; although you must define locations for each of these tee boxes for each hole. See an example below:  
```
{
    "Course Info": {
        "Tee Colors": ["Black", "Blue", "White", "Red"]
    }
}
```
### Terrain Mapping  
OSG can use multiple methods to define where different terrain types exist on your course.  
The following is a list of terrain types that are currently supported:  
- Green
- Fairway
- Rough
- Sand
- Water
- Penalty  
#### Texture Mapping
The Terrain3D plug-in used in OSG keeps an array of textures used when creating your course. We can get the texture at any location in order to determine what terrain type the ball is currently resting on. If you use this method, you must be consistent on which textures you use to define different terrain types. However, you are able to map multiple textures to the same terrain type. See an example below:  
```
{
    "Course Info": {
        "Texture Indices": {
            "Green": [0],
            "Fairway": [1],
            "Rough" : [2],
            "Sand": [3],
            "Water": [4],
            "Penalty": [5]
        }
    }
}
```  
#### Color Mapping
Terrain3D is also able to determine the color value of a color map at any location. In a similar way to textures, we can use this map to determine terrain type. It is recommended to use clearly identifiable colors when designing your course to reduce errors. An example color map is given below:  
```
{
    "Course Info": {
        "Color Map" : {
            "Green": ["FF0000"],
            "Fairway": ["00FF00"],
            "Rough" : ["0000FF"],
            "Sand": ["FFFF00"],
            "Water": ["00FFFF"],
            "Penalty": ["FF00FF"]
        }
    }
}
```  
#### SVG Color Mapping
Coming soon!  

## Hole Info
The information for every hole needs to be defined in a "Hole Info" block. The par, hole location, and tee box locations need to be defined for every hole. Hole locations will be defined as (x, z) coordinates and tee box locations will be defined as (x, z, alpha) coordinates that will be automatically placed at the correct y location. The alpha value defines the alignment of the tee boxes with a value of 0 aligned with hitting along the x-axis. An example is given below:
```
{
    "Hole Info": {
        "Hole 1": {
            "Par": 4,
            "Hole Location": [385, -10],
            "Tee Boxes": {
                "Black": [0.0, 0.0, 20.0],
                "Blue": [10.0, 0.0, 20.0],
                "White": [25.0, 3.0, 20.0],
                "Red": [50.0, -5.5, 20.0]
            }
        }
    }
}
```