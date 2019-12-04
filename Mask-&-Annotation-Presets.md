As of v0.7.0, you can use presets for annotation color/label pairs.  To use a preset, first go to the settings page by clicking on the gear icon:

![Screenshot from 2019-12-03 19-00-46](https://user-images.githubusercontent.com/28938011/70103307-66479600-1600-11ea-85c7-6626013c3d74.png)

If you are using the chrome extension, you can also get to this page by right clicking on the extension icon, then "Options" (upper right). 

Have an XML file ready that looks like this:

```xml
<Mask>
  <Background>#cd7f32</Background>
  <Annotations>
    <Annotation color="#ff0000">Label 1</Annotation>
  </Annotations>
</Mask>
```
You do not need to include a DOCTYPE or processing instruction tag. Masks can be taken from an existing X3P file by opening its manifest.xml file and looking for a Mask element in Record3.  

Once you are on the settings page and have a preset file ready, click on "Upload Preset":

![Screenshot from 2019-12-03 19-13-43](https://user-images.githubusercontent.com/28938011/70103830-d1de3300-1601-11ea-9d4e-757c3bbc30b0.png)

Select your mask file, then click "Return to Application".  

## Feature Ideas / Future
* Ability to make the mask of a currently-open X3P file the preset.
* A graphical preset creator
* Preset database
* Ability to save multiple presets, select one before or while editing an X3P file






