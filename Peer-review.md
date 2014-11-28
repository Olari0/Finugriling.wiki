Peer review for Rapid Prototyping Engine for AngularJS applications

##Code review
####AngularJS
1) Code is not minification safe. For example: directives.js

```javascript
/* ... */
directive('preview', function ($compile) {
}
/* ... */
```

Some JS minifiers rename variables and dependency injector cannot inject compiler service anymore. 
Should use:

```javascript
/* ... */
directive('preview', ['$compile', function ($compile) {
}];
/* ... */
```


2) components.js

95: `checkField()`. Field is considered invalid only if its value is empty string. Any value equivalent to boolean false, including "undefined", but excluding 0(number) should be considered invalid.
		This function should be also refactored into a common service.

286: `weekStart: 0;` Javascript labels should follow a statement and is used in loops. This is most likely a typo of assignment.

3) `$scope.setAlerts()` is duplicated three times. Should create a service or define this method in $rootScope.

4) Copy-paste code. For example the datepicker which starts with faulty label `weekStart: 0;`. Should be refactored into more generic component.

5) uigComponent.js 

41, 43, 44: Semicolon not required after closing bracket.

6) Meaningless variable names should be avoided. Variable name should describe it's contents.
screen.js: 

```javascript
/* ... */
var a = $scope.$parent.selectedScreen = uiScreen.create({ // ....
```

7) Unused variables and code should be removed. Same example as above.

#### HTML/CSS
1) Missing element IDs. Labels should point to an element that they are for. `<label for="elementID">` should refer to element ID. For example in components.tpl.html

2) CSS class selector can be used for selecting by class. Attribute selector not needed for this.

app.css: 
```css
/* ... */
table[class="table1"] tr:nth-child(odd) {
/* ... */
```



##Installation test. 
Used the guide from here: https://github.com/a71993/AngularProtoypeEngine/wiki/Startup-guide-%28updated%29

Installation guide is well detailed and good. Got the application built and working without any major problems. Only tiny error is that the server runs on port 8080 but that might depend on the client's PC.

During the install process when doing: Go to protoAngular folder in command line and execute:
npm install

I got these two warnings at start:

npm WARN package.json angularprototypeengine@0.0.1 no repository field.

npm WARN package.json angularprototypeengine@0.0.1 No README data

but they didn't seem to be effecting the overall process. 

No guide for Linux installation.


##Acceptance test. 
The basic necessary features that were in scope for iteration 3 are implemented - Ability to create screens, components etc and save them and retrieve them from database. 

UIG components can be loaded and seen from the database. No ability to add or save them, even though that was in scope for iteration 3.

Non functional requirements are fulfilled except for possibly the Usability one - "Learning how to create prototype with this application should not take more than an hour for analysts with basic HTML(with Angular syntax) skills.". Webapp isn't intuitive enough and could be better designed, for example differentiating the "New componenent" buttons from already existing components to reduce confusion. Text boxes for component editings are too small. Component page requires a lot of vertical scrolling (and sometimes horizontal) back and forth making the editing not very pleasant.

New component - Edit data - doesn't do anything, can't choose any fields.

There is a bug on the tables example code. The column title for the Office sorting overlaps with other text in Mozilla Firefox. 

From the functionality description you get the impression that when you add a new item you should be able to simply import any existing widget/building block. So far it seems you can only do it by finding the code itself and copy/pasting it manually. 

When saving a new component then you stay on the new components page, but since the new components page isn't reflected in the web address (via adding the components name after saving) then on refresh you get taken back to the default components page.

When pressing back on the browser you get taken back to one of the new project views but the save button disappears. Also it doesn't seem to be consistent on to which new view it takes you.