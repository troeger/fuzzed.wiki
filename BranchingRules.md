## Branching Rules

 * Everybody can commit to _default_, if the source code changes do not reflect a particular feature, such as documentation.
 * Breaking things are submitting heavy model changes in _default_ is bad. Use a dedicated _feature_ branch instead.
 * New features are developed in a _feature/xxx_ branch. Such new feature branches are forked from the the _default_ branch. If the developer wants to have a stable starting point, he may fork the new feature branch from the last release tag. After finishing, the developer merges the _feature_ branch into the _default_ branch and closes it.
 * Hot fixes are are developed in a _hotfix/xxx_ branch. Such new hotfix branch is forked from a release tag.  
 * Product releases are tags in the _default_ branch. Version numbers of the product are reflected in the tag name.
