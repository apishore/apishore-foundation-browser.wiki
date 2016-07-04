# Scrollable module

| Class | Description
| --- | --- |
| .as-vscroll | Vertically scrollable area |
| .as-hscroll | Horizontally scrollable area |
| .as-scroll | Scrollable area |

# Modifiers

If you need custom scrollable, the best way is to create angular directive which will modify scrollable areas.

```
angular.module("your-module").directive('asVscroll', function(taSelection, $timeout) {
	return {
		restrict : 'C',
		scope: false,
		link : function($scope, element, attrs) {
			//TODO: configure custom scroll here
		}
	}
});
```

# Path
modules/scrollable
