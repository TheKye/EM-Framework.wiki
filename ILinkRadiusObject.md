# <span style="color: green">`ILinkRadiusObject`</span>

The <span style="color: green">`ILinkRadiusObject`</span> is an Interface implementation. 
It allows you to make your Storage Objects Link Distance Overridable to allow either:

- Other Modders
- Server Owners

To customize How Far your Storage Items Link Distance can reach. 

The implementation of the <span style="color: green;">`ILinkRadiusObject`</span> can be used on Any Storage Object.

Below is the Implementation of the <span style="color: green !important;">`ILinkRadiusObject`</span>:

---

### Implementation

---
The implementation uses a specific data structure and is setup in a specific way for it to be able to work. 

Working with the implementation will be confusing to start with as it is not a normal implementation of the Link Distance setup. (Okay its pretty close)

```cs
private static readonly LinkModel LinkDefaults = new(typeof(RandomObject)) 
{ LinkRadius = 12, };
```

Here is each component broken down and explained:

---

`typeof(Item)`

This is The item you are connecting the Resolver too.

---

`LinkRadius`

This is The Link Connection Distance in X,Y,Z. if set to say 12 it will spread out 11 Blocks from the Placement Block as the First number is used for the placement position.

---

### <span style="color: green !important;">`Setting It Up`</span>

---
These are the values that are required when using this on the Your Storage Objects.

Anything Marked with an Asterixis (//*) is Required (Attributes Not Included)

```cs
    public partial class RandomObject : WorldObject, IRepresentsItem, IStorageSlotObject
    {
        public override LocString DisplayName => Localizer.DoStr("Random Item");
        public override TableTextureMode TableTexture => TableTextureMode.Metal;
        public Type RepresentedItemType => typeof(RandomItem);

        private static readonly LinkModel LinkDefaults = new(typeof(RandomObject)) 
        { LinkRadius = 12, }; //Link Distance
        private static readonly StorageSlotModel SlotDefaults = new(typeof(RandomObject)) 
        { StorageSlots = 10 }; //This is the IStorageSlotObject

        public RandomObject() { }

        static RandomObject()
        {            
            EMLinkRadiusResolver.AddDefaults(LinkDefaults);
            EMStorageSlotResolver.AddDefaults(SlotDefaults);
        }
```

And thats it! you can now override the storage objects link distances with other mods and the EM Configure Plugin (Built In)