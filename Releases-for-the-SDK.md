We use release labels to ship versions of this sample in the Dart editor. A label provides a URL that lets the editor download a zip file with the contents of the sample.

This page covers how we use these labels and what is our release process.

### Release labels

Labels are named `requires-x.y` to indicate that a release is meant to work on multiple SDK versions (in this case any SDK after `x.y` up to the next release label). Because the smaller digits of the version are meant to be patches without new features, we (hopefully) shouldn't need labels like `requires-x.y.z+w`.

Example: if we have both `requires-1.2` and `requires-1.7`, the version at `requires-1.2` should work for the SDK versions 1.2, 1.3, 1.4, 1.5, and 1.6, while `requires-1.7` will work for SDK 1.7 onwards.

### Update process

Depending on the kind of change, there are two ways in which we release a new version of TodoMVC for editor users.

  1. SDK backward compatible changes

  If the new version of TodoMVC will continue to work in an old SDK, the release consist of reassigning an existing label to a new commit.

  For example, if the latest label is `requires-1.2` and a new change in TodoMVC is made when SDK 1.4 is out, but the changes will continue to work in 1.2 and 1.3, then we'll move the `requires-1.2` label to point to the latest commit in master. All versions of the editor will automatically get the new release next time someone tries to load the TodoMVC sample.

  To reassign a tag we simply force-push the tag after you reassign it locally:
  ```
    # Ensure you are on the commit you want to release, e.g. tip of master
    git checkout master
  
    # Delete the old tag
    git tag -d requires-1.2

    # Move it to the release commit
    git tag requires-1.2

    # forces the tag to the new commit
    git push origin +requires-1.2
  ```

  2. Require a new SDK

  If the new version of TodoMVC uses a feature that wasn't available in previous versions of the SDK, we
need to create a new label, update the [editor sources][1] to point to the new release label, and create a [merge request][2] to release the editor change.

  For example, `async/await` was added in 1.9, if we start using this in the TodoMVC code, we need to keep `requires-1.2` as it was before, but we should create a new label `requires-1.9` to release the new changes. All editors before 1.9 will continue to download the old example, but the editor at 1.9 will be updated to use the new label.

[1]:https://code.google.com/p/dart/source/browse/branches/bleeding_edge/dart/editor/tools/plugins/com.google.dart.tools.ui/samples/todomvc.xml
[2]:https://code.google.com/p/dart/issues/entry?template=Merge%20request%20from%20developer