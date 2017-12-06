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
