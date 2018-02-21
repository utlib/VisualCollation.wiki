# Table of Contents

* [The Global Idea](#the-global-idea)
* [The Viscoll Collation Workspace](#the-viscoll-collation-workspace)
* [Making a Selection](#making-a-selection)
* [Adding and Deleting Groups](#adding-and-deleting-groups)
* [Adding and Deleting Leaves](#adding-and-deleting-leaves)
* [Conjoins](#conjoins)
* [Generating Folio or Page Numbers](#generating-folio-or-page-numbers)
* [Editing Attributes](#editing-attributes)
* [Sewing and Tacketing](#sewing-and-tacketing)
* [Tabulating Leaf Attributes](s#tabulating-leaf-attributes)
* [Filtering](#filtering)

# The Global Idea

Viscoll models the collation structure of a manuscript by decomposing it into the following entities:

* _Group:_ Any ordered set of leaves and/or subgroups bound in a cohesive unit. This can represent quires, chapters, sections, etc.
* _Leaf:_ One single sheet of writing material extending outwards from the bound spine, with a recto side (upper) and a verso side (lower). Note that Viscoll treats a bifolium as two leaves associated with each other via a special "conjoined to" relationship.
* _Side:_ One side of a leaf. Can be recto (upper) or verso (lower).
* _Note:_ A reusable tag with a title and description that can be applied to any number of groups, leaves and/or sides.

After building the collation, Viscoll can produce a diagram in image form, a data dump in JSON form for backup, or an export in XML form for use with other related tools of [the Viscoll family](https://github.com/leoba/VisColl).

# The Viscoll Collation Workspace

The Viscoll collation workspace features three visualization modes.

## Visual Mode

This mode allows you to build your collation in on a visual map.

![viscoll-collations-mode-01](/uploads/72126c22e678988445daed70b58032b4/viscoll-collations-mode-01.png)

1.  The interactive visual map.
2.  An active selected leaf.
3.  Editable properties of the selected leaf.
4.  Actions applicable to the leaf (adding groups/leaves next to the leaf, delete the leaf)

## Tabular Mode

This mode allows you to build your collation on an item-by-item basis.

![viscoll-collations-mode-02](/uploads/54b82d5e407e2acb9867b4583b65502f/viscoll-collations-mode-02.png)

1.  The interactive visual map.
2.  An active selected leaf.
3.  Editable properties of the selected leaf.
4.  Actions applicable to the leaf (adding groups/leaves next to the leaf, delete the leaf)

## Viewing Mode

This mode is a read-only preview of the resulting collation.

![viscoll-collations-mode-03](/uploads/a036ee20014d919a67bcb3cab14db801/viscoll-collations-mode-03.png)

You can toggle the image viewer to view the recto and verso sides of a selected leaf simultaneously.

![viscoll-collations-mode-04](/uploads/72ee4a5e03d7590af80803f75cba56cd/viscoll-collations-mode-04.png)

# Making a Selection

To select a group or leaf, simply click on it. Clicking again deselects it.

To select multiple groups or leaves (type cannot be mixed), you can do one of the following:

* By holding down Shift while clicking on two groups/leaves spaced apart. This will select all groups/leaves in the range, including both ends.
* By holding down Ctrl while clicking on multiple groups/leaves/sides. This will select all the groups/leaves/sides you clicked on.
* By selecting an option under "Selector" in the side menu. This will select all entities in the project specified by the option you chose.

# Adding and Deleting Groups

To add a new group to an empty project, select "Add New Group" in Visual or Tabular Mode.

![viscoll-add-group-00](/uploads/1e524bc6f083f8796d3d0dbdfd3f3dfe/viscoll-add-group-00.png)

Te add a new group to an existing project, select a group and click "Add", then specify whether you would like to add a new group above, below or inside the selected group.

![viscoll-add-group-01](/uploads/76a3bdee4bbe2c3c801d6c6350a9215e/viscoll-add-group-01.png)

![viscoll-add-group-02](/uploads/14adbb7285f6e4eb96fc48072e4b4805/viscoll-add-group-02.png)

In either case, you can specify how many groups to insert, and optionally how many leaves are in each and whether they are conjoined. Finish by selecting "Submit".

![viscoll-add-group-03](/uploads/db0055890a2c5b1cd18245e84a8293c8/viscoll-add-group-03.png)

# Adding and Deleting Leaves

To add new leaves, select a group in Visual or Tabular Mode, then select "Add" > "Add Leaf(s) Inside".

![viscoll-add-leaf-01](/uploads/caaf46113a6bdcc588e3684cc9227269/viscoll-add-leaf-01.png)

Specify the number of leaves to insert and whether they are conjoined, then select "Submit".

![viscoll-add-leaf-02](/uploads/cf71310066a72d85f5c04d8f141e78c1/viscoll-add-leaf-02.png)

# Conjoins

Conjoins describe the contiguous attachment of pages within a quire. By default, conjoined leaves form a series of nested "U" shapes when viewed from the side. In the example below, Quire 1 contains 4 conjoined leaves and Quire 2 contains 4 unconjoined leaves.

![viscoll-conjoins-01](/uploads/f40b1821eb6e4635175ac2fca9ea929c/viscoll-conjoins-01.png)

To conjoin a series of unconjoined leaves, select them in Visual or Tabular Mode, then click "Conjoin Selected Leaves". Note that if there is an odd number of selected leaves, the middle leaf will be left unconjoined.

![viscoll-conjoins-02](/uploads/d55304c3844dd613fb124ad1889e77cc/viscoll-conjoins-02.png)

![viscoll-conjoins-03](/uploads/523ed7361bf4301d546fdb916fa673e5/viscoll-conjoins-03.png)

To remove a leaf from a conjoin, select it in Visual or Tabular mode, then set its "Conjoined To" attribute back to None. Note that this will also release the other attached leaf from the conjoin.

![viscoll-conjoins-04](/uploads/8ac52b008c6c05f78309ca31865d4096/viscoll-conjoins-04.png)

![viscoll-conjoins-05](/uploads/988e367be38d26b897802dee53cf054f/viscoll-conjoins-05.png)

# Generating Folio or Page Numbers

To generate folio or page numbers, select multiple leaves, then select the "Generate Folio/Page Numbers" button.  

![generate_folio-page_01](/uploads/f698596833fb829a719961a6e8a27c16/generate_folio-page_01.png)

Select "Folio numbers" or "Page numbers", then specify the value that you want to start the folio/page numbers with and then select "Submit".

![generate_folio-page_02](/uploads/18917ee7f5ba877a9fc4847381b5ca95/generate_folio-page_02.png)

# Editing Attributes

To edit attributes, select a group, leaf or side, then simply select new values for attributes on the attributes you wish to change. Your changes will be saved automatically.

![viscoll-edit-attributes-01](/uploads/06f62474510806b0fc763c2590133183/viscoll-edit-attributes-01.png)

To edit attributes in bulk, select two or more groups, leaves or sides (type cannot be mixed). Tick the checkboxes beside the attribute(s) that you wish to change, then select a new value for each. Click "Submit Changes" to finish.

![viscoll-edit-attributes-01a](/uploads/d5eb0f0c2b9d0fdc0fb3710a62637f25/viscoll-edit-attributes-01a.png)

## Sewing and Tacketing

Sewing and tacketing are special attributes applied to conjoined leaves within a group. You can apply these using Visual Mode or Tabular Mode.

### In Visual Mode

Select a group of conjoined leaves, then click the + button for sewing or tacketing.

![viscoll-edit-attributes-02](/uploads/eb494d2aa6b1c2dce13a62aa022e467d/viscoll-edit-attributes-02.png)

Drag a line across the conjoins to sew or tacket.

![viscoll-edit-attributes-03](/uploads/fa872db04f16f035140624914dc70ac9/viscoll-edit-attributes-03.png)

### In Tabular Mode

Select a group of conjoined leaves, then click the + button for sewing or tacketing.

![viscoll-edit-attributes-04](/uploads/eea087b2f22fffd560b9040cc2a34e82/viscoll-edit-attributes-04.png)

Specify the starting and ending leaves, then click "Submit".

![viscoll-edit-attributes-05](/uploads/e5ce081ed6950ba929f1d66488b3df2e/viscoll-edit-attributes-05.png)

# Tabulating Leaf Attributes

In Tabular Mode, you can view leaf properties in table form. Select any leaf, then click on the eye icon next to an attribute to toggle it. Its value across all leaves will be shown as a table column.

![viscoll-tabulate-attributes-01](/uploads/e9a8e8662629ad10ab726eb0138bc6c6/viscoll-tabulate-attributes-01.png)

To hide the attribute column again, click on the eye icon again.

# Filtering

In all three modes, you can use the attribute filter to quickly find highlight and select groups, leaves, sides and/or notes.

To toggle the attribute filter, click "Filter" on the top bar.

![viscoll-filter-01](/uploads/2c6fce3614e205d7f6c94d2f04b5e7be/viscoll-filter-01.png)

The following search form will appear:

![viscoll-filter-02](/uploads/a4c7fa111859830e0ae41677d7e5fe66/viscoll-filter-02.png)

* _Type:_ The type of entity to find. This can be Group, Leaf, Side or Note.
* _Attribute:_ The attribute to filter by.
* _Condition:_ The operator to use to compare with the given value. This can be "equals", "not equals", "contains" or "not contains", depending on the attribute.
* _Value:_ The value to search by.
* _Conjunction:_ If you have multiple filter conditions, you can choose AND to find only entities fitting all the conditions you specified, or OR to find entities that fit any of the conditions.

As soon as you complete your first filtering condition, the view will automatically start highlighting all matches. From there, you can:

* Click + to include additional filtering conditions. You will be required to specify AND or OR to relate the new condition with existing one(s).
* Click the "Select..." dropdown to select or deselect the matched entities. This allows you to edit their attributes or delete them.

![viscoll-filter-03](/uploads/741aa431a69d3cc48451f645fbb2d25e/viscoll-filter-03.png)

Once you are done with the filter and wish to return to a normal view, click "Clear Filter" to reset the conditions, then click "Hide Filter".

![viscoll-filter-04](/uploads/6c72b0a8c3c085509e728cb2646acf65/viscoll-filter-04.png)
