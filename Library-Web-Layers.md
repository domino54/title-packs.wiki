This library allows to display custom manialink layers from URLs or manialink codes, just by putting them in hidden script setting, separated with spaces. Useful for displaying custom server widgets, eg. music plugin, logos, context menus.

**[Download](https://github.com/domino54/title-packs/blob/master/Scripts/Libs/domino54/WebLayers.Script.txt)**

### Functions

##### GetScriptVersion
* Returns `Text` containing actual script version (`"YYYY-MM-DD"`).

##### GetScriptName
* Returns `Text` containing actual script name (`"WebLayers.Script.txt"`).

##### Update
* Loads and displays custom layers from URLs and/or manialink codes, separated with spaces. If a layer is loaded and it's not present after setting change, the layer will be detached and destroyed.
* Put this function inside `***Yield***` label, using hidden script setting as the parameter.
* Parameters:
	* `Text _LayersURLs`: Setting containing custom layers addresses.