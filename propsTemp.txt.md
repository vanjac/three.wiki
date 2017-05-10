`propsTemp.txt` is a temporary file in the [[Game Directory|Game-Directory]]. It is created by the editor for editing the properties of objects with your default text editor. See the [[Editor Interface|Editor-Interface#general]] page for the controls for editing properties of objects, and the [[Scripting|Scripting]] page for a description of the functions of each property.

Most properties are single line properties, with the format `propertyName=value`. Properties can optionally have multiple lines of text for the value - this is used mostly for inline scripts. The syntax for this is:

    propertyName:
    value line 1
    value line 2
    value line 3
    ~~~
