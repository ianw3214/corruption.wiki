Sample new component:

```c++
class NewComponent : public Component
{
public:
    REGISTER_COMPONENT();

    virtual void Update(float delta) override;

    virtual void Read(std::ifstream& file) override;
    virtual void Write(std::ofstream& file) override;
protected:
    Oasis::Reference<Entity> m_entity;
};

//////////////////////////////////////
// In the implementation file, remember to use the IMPL_COMPONENT(Component) macro
// NewComponent.cpp
#include "NewComponent.hpp"
IMPL_COMPONENT(NewComponent)

// Implementation here...
```

The two macros are very important for serialization, if the component is to be serialized don't forget to use the two macros in the .h and .cpp files.

> REGISTER_COMPONENT();
> IMPL_COMPONENT(ComponentName);

Also, remember to register the component in the entitySerializer:

```c++
RegisterComponent<NewComponent, 5>();
```

The index will depend on the number of current components, it should be fairly intuitive. This is not a very good system since so many things are hard coded, better solutions will be examined in the future.