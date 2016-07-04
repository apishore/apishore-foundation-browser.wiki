# Grid system

Our grid system is based on flexbox. It is not well suited for manual coding, but made in respect of code generation.

Grid system supports any count of columns between 2 and 16. If you project require more or less count of possible grid systems, modify $as-grid-max-cols variable.

#Basic usage
```html
<div class="as-grid-container as-grid-container-demo">
	                <!-- ngRepeat: col in [1,2,3,4,5,6,7,8,9,10,11] --><div class="as-grid-row ng-scope" ng-repeat="col in [1,2,3,4,5,6,7,8,9,10,11]">
		                <div class="as-grid-cell asa-1-of-12 as-grid-cell-demo">
		                1/12
		                </div>
		                <div class="as-grid-cell asa-11-of-12 as-grid-cell-demo">
		                11/12
		                </div>
	                </div><!-- end ngRepeat: col in [1,2,3,4,5,6,7,8,9,10,11] --><div class="as-grid-row ng-scope" ng-repeat="col in [1,2,3,4,5,6,7,8,9,10,11]">
		                <div class="as-grid-cell asa-2-of-12 as-grid-cell-demo">
		                2/12
		                </div>
		                <div class="as-grid-cell asa-10-of-12 as-grid-cell-demo">
		                10/12
		                </div>
	                </div><!-- end ngRepeat: col in [1,2,3,4,5,6,7,8,9,10,11] --><div class="as-grid-row ng-scope" ng-repeat="col in [1,2,3,4,5,6,7,8,9,10,11]">
		                <div class="as-grid-cell asa-3-of-12 as-grid-cell-demo">
		                3/12
		                </div>
		                <div class="as-grid-cell asa-9-of-12 as-grid-cell-demo">
		                9/12
		                </div>
	                </div><!-- end ngRepeat: col in [1,2,3,4,5,6,7,8,9,10,11] --><div class="as-grid-row ng-scope" ng-repeat="col in [1,2,3,4,5,6,7,8,9,10,11]">
		                <div class="as-grid-cell asa-4-of-12 as-grid-cell-demo">
		                4/12
		                </div>
		                <div class="as-grid-cell asa-8-of-12 as-grid-cell-demo">
		                8/12
		                </div>
	                </div><!-- end ngRepeat: col in [1,2,3,4,5,6,7,8,9,10,11] --><div class="as-grid-row ng-scope" ng-repeat="col in [1,2,3,4,5,6,7,8,9,10,11]">
		                <div class="as-grid-cell asa-5-of-12 as-grid-cell-demo">
		                5/12
		                </div>
		                <div class="as-grid-cell asa-7-of-12 as-grid-cell-demo">
		                7/12
		                </div>
	                </div><!-- end ngRepeat: col in [1,2,3,4,5,6,7,8,9,10,11] --><div class="as-grid-row ng-scope" ng-repeat="col in [1,2,3,4,5,6,7,8,9,10,11]">
		                <div class="as-grid-cell asa-6-of-12 as-grid-cell-demo">
		                6/12
		                </div>
		                <div class="as-grid-cell asa-6-of-12 as-grid-cell-demo">
		                6/12
		                </div>
	                </div><!-- end ngRepeat: col in [1,2,3,4,5,6,7,8,9,10,11] --><div class="as-grid-row ng-scope" ng-repeat="col in [1,2,3,4,5,6,7,8,9,10,11]">
		                <div class="as-grid-cell asa-7-of-12 as-grid-cell-demo">
		                7/12
		                </div>
		                <div class="as-grid-cell asa-5-of-12 as-grid-cell-demo">
		                5/12
		                </div>
	                </div><!-- end ngRepeat: col in [1,2,3,4,5,6,7,8,9,10,11] --><div class="as-grid-row ng-scope" ng-repeat="col in [1,2,3,4,5,6,7,8,9,10,11]">
		                <div class="as-grid-cell asa-8-of-12 as-grid-cell-demo">
		                8/12
		                </div>
		                <div class="as-grid-cell asa-4-of-12 as-grid-cell-demo">
		                4/12
		                </div>
	                </div><!-- end ngRepeat: col in [1,2,3,4,5,6,7,8,9,10,11] --><div class="as-grid-row ng-scope" ng-repeat="col in [1,2,3,4,5,6,7,8,9,10,11]">
		                <div class="as-grid-cell asa-9-of-12 as-grid-cell-demo">
		                9/12
		                </div>
		                <div class="as-grid-cell asa-3-of-12 as-grid-cell-demo">
		                3/12
		                </div>
	                </div><!-- end ngRepeat: col in [1,2,3,4,5,6,7,8,9,10,11] --><div class="as-grid-row ng-scope" ng-repeat="col in [1,2,3,4,5,6,7,8,9,10,11]">
		                <div class="as-grid-cell asa-10-of-12 as-grid-cell-demo">
		                10/12
		                </div>
		                <div class="as-grid-cell asa-2-of-12 as-grid-cell-demo">
		                2/12
		                </div>
	                </div><!-- end ngRepeat: col in [1,2,3,4,5,6,7,8,9,10,11] --><div class="as-grid-row ng-scope" ng-repeat="col in [1,2,3,4,5,6,7,8,9,10,11]">
		                <div class="as-grid-cell asa-11-of-12 as-grid-cell-demo">
		                11/12
		                </div>
		                <div class="as-grid-cell asa-1-of-12 as-grid-cell-demo">
		                1/12
		                </div>
	                </div><!-- end ngRepeat: col in [1,2,3,4,5,6,7,8,9,10,11] -->
                </div>
```
#Path

modules/grid-system
