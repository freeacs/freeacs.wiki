edit `/etc/java-8-openjdk/accessibility.properties`
to

```
#
# The following line specifies the assistive technology classes 
# that should be loaded into the Java VM when the AWT is initailized.
# Specify multiple classes by separating them with commas.
# Note: the line below cannot end the file (there must be at
# a minimum a blank line following it).
#
assistive_technologies=
```

that said remove `org.GNOME.Accessibility.AtkWrapper`, assistive_technologies should be blank.