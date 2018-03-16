# Tutorial

The Planner can be found under the 'Osteotomy Planning' category

## Input Data
Instructions for creating a model hierarchy (and a demo data set) can be found [here](Creating-a-Model-Hierarchy-for-Osteotomy-Planner)

## Demo video coming soon!

## Module Sections

### Inputs

Here you can specify the model hierarchy to be used.  The active hierarchy will be displayed in the tree view.  The tree view allows the user to control the visibility and opacity of the models.  It also allows the activation of a 3d transform widget to translate and rotate each model

The 'Set pre-op state' button allows for the saving of the current model state for later metric computations

### References

Additional reference models from the Slicer scene can be selected here. These references are used to produce metrics in the final sections

### Cutting

Models in the hierarchy can be cut using user position-able planes.  When a model is selected to be cut ('Preview Cut' button), an interactive plane appears in the 3D view.  The plane can be moved and then the updated cut results viewed with the 'Adjust cut' button.  Using the 'Confirm Cut' button will remove the original bone from teh hierarchy and replace it with the two new pieces.  Models may be cut multiple times.

### Bending (Under construction!)

### Metrics

