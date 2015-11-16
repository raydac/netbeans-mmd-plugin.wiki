# File paths
## Relative paths
The Plugin calculates paths only relative to the project(module) folder, all links to files placed outbound of the zone, will be saved as absolute ones. It is possible to disable saving of relative paths and use only absolute ones through plugin options (facet in IDEA). An Absolute file path has special mark on mind map. 

# Mouse wheel
## Scale map
Mouse wheel allows to scale map if to press CTRL in the same time.

# Drag-and-Drop
## Drag-and-Drop files from NetBeans explorer
You can drag and drop NetBeans explorer nodes just to topics, if such node contains a link to file then the file link will be added to the target topic. If the file in the project scope then the path will be relative one else it will be an absolute path and in the case the file icon will contain special yellow marker.  

## Drag-and-Drop topics within a mind map
Reordering of topics in the mind map is allowed through D&D operations. In the case you see the destination position of the dragged topic which is shown as half-transparent area. If you start dragging of topic with pressed CTRL (in Mac also CMND) button then the dragged topic will be added as a "Jump" to the destination topic.


# Keyboard
## Keyboard shortcuts
- __TAB__ - if there is focused topic then a TAB pressing will generate new child for the topic and start edit mode for the new topic
- __ESC__ - if there is a topic in edit mode then the edition will be canceled, if the the topic can be removed because doesn't contain any info, then it will be removed.  
- __CTRL+SPACE__ - if press the combination in focused map but without any focused element, then the root will be selected. If the combination pressed with focused element in the map then the edit mode for the element will be started.
- __ENTER__ - if there is a focused topic then its new child will be created and the topic edit mode will be activated. If press the key during the topic text edit mode then text will be saved and the mode will be deactivated. If you want place ENTER into text of topic then use SHIFT+ENTER.
- __CURSOR KEYS__ - allows navigation in the map