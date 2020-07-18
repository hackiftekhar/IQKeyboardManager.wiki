## 1) Manually enable IQKeyboardManager Swift Version.

From Swift 1.2, the compiler no longer allows to override `class func load()` method, so you need to manually enable IQKeyboardManager using the below line of code in AppDelegate.

```swift
    IQKeyboardManager.sharedManager().enable = true
```
## 2) IQLayoutGuideConstraint with CocoaPods or Carthage. (Below v6.0.0)

For CoacoaPods or Carthage, IQLayoutGuideConstraints may not be visible in the storyboard. For a workaround, you should set it programmatically

## 3) Keyboard does not appear in iOS Simulator
([#62](https://github.com/hackiftekhar/IQKeyboardManager/issues/62), [#72](https://github.com/hackiftekhar/IQKeyboardManager/issues/72), [#75](https://github.com/hackiftekhar/IQKeyboardManager/issues/75), [#90](https://github.com/hackiftekhar/IQKeyboardManager/issues/90), [#100](https://github.com/hackiftekhar/IQKeyboardManager/issues/100))

![Known Issue](https://raw.githubusercontent.com/hackiftekhar/IQKeyboardManager/v3.3.0/Screenshot/IQKeyboardManagerKnownIssue1.png)

If the keyboard does not appear in iOS Simulator and the only toolbar is appearing over it (if enableAutoToolbar = YES), then check this setting

***Xcode 6:-*** Goto ***iOS Simulator->Menu->Hardware->Keyboard->Connect Hardware Keyboard***, and deselect that.

***Xcode 5 and earlier:-*** Goto ***iOS Simulator->Menu->Hardware->Simulate Hardware Keyboard***, and deselect that.

## 4) setEnable = NO doesn't disable automatic UIToolbar
([#117](https://github.com/hackiftekhar/IQKeyboardManager/issues/117), [#136](https://github.com/hackiftekhar/IQKeyboardManager/issues/136), [#147](https://github.com/hackiftekhar/IQKeyboardManager/issues/147))

If you set ***[[IQKeyboardManager sharedManager] setEnable:NO]*** and still automatic toolbar appears on textFields? Probably you haven't heard about ***@property enableAutoToolbar***.

***@property enable:*** It enables/disable managing distance between keyboard and textField, and doesn't affect autoToolbar feature.

***@property enableAutoToolbar:*** It enable/disable automatic creation of toolbar, please set enableAutoToolbar to NO if you don't want to add an automatic toolbar.

## 5) Not working when pinning textfield from TopLayoutguide (Below v6.0.0)
([#124](https://github.com/hackiftekhar/IQKeyboardManager/issues/124), [#137](https://github.com/hackiftekhar/IQKeyboardManager/issues/137), [#160](https://github.com/hackiftekhar/IQKeyboardManager/issues/160), [#206](https://github.com/hackiftekhar/IQKeyboardManager/issues/206))

Now IQKeyboardManager can work with topLayoutConstraint and bottomLayoutConstraint with a bit of manual management. Please check below ***Manual Management->Working with TopLayoutGuide and BottomLayoutGuide*** section.

## 6) Toolbar becomes black while popping from a view controller
([#374](https://github.com/hackiftekhar/IQKeyboardManager/issues/374))

This issue happens when there is a textField active on a view controller and you navigate to another view controller without resigning currently active textField. This is an iOS issue and happens even if you don't integrate the library.

![image](https://raw.githubusercontent.com/hackiftekhar/IQKeyboardManager/master/Screenshot/BlackToolbarIssue.jpg)

For a workaround, you can resign currently active textField in `viewWillDisappear` method.

```objc
  -(void)viewWillDisappear:(BOOL)animated
  {
    [super viewWillDisappear:animated];
    [self.view endEditing:YES];
  }
```
## 7) UI Picker view not showing correctly ios 11 Xcode 9 #1020

![image](https://user-images.githubusercontent.com/25176835/30952143-1302278c-a440-11e7-858b-a817166d929d.png)

This issue happens in Xcode 9 iOS 11 most probably while using UIPickerView. 

For a workaround, you can do the following in your view viewDidLoad
```swift
    self.pickerView.translatesAutoresizingMaskIntoConstraints = false
```

## 8) Toolbar floating at the top

![image](https://user-images.githubusercontent.com/15886508/44581598-ffa1be80-a7a6-11e8-99f3-201e52d0b357.PNG)

This issue happens when the user navigates to another screen while the keyboard is still shown on the current screen. 

For a workaround, you can `endEditing` the view in your viewWillDisappear
```swift
override func viewWillDisappear(_ animated: Bool) {
   super.viewWillDisappear(animated)
   view.endEditing(true)
 }
```


## 9) Black area at the top when dismissing the keyboard.

This issue usually happens when you write `becomrFirstResponder` in viewDidLoad or viewWillAppear. Since the library does not know the view position when viewDidLoad or viewWillAppear is getting called, the library behave abnormally. 

For a workaround, call `becomeFirstResponder` from viewDidAppear