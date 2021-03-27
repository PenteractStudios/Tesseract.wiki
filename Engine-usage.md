# Creating a new component type:

1. Add a new ComponentType for the new component
2. Add REGISTER_COMPONENT to the .h of the new component
3. Create a new VectorMap for the new component in ModuleScene.h
4. Add the new component to the ByTypeAndId functions in GameObject.cpp
5. Implement DuplicateComponent for the new component
6. Add the "Add Component" functionality in PanelInspector.cpp (ln. 62)

# Creating a new resource type:

1. Add a new ResourceType for the new resource
2. Add REGISTER_RESOURCE to the .h of the new resource
3. Add the new resource to the GetResourceTypeName and GetResourceTypeFromName functions in ResourceType.cpp
4. Add the new resource to the ModuleResource::CreateResourceByTypeAndID function in ModuleResources.cpp