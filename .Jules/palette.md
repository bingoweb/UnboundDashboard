## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Screen Readers on Complex Buttons]
**Learning:** Screen readers do not always announce the textual content inside WPF Buttons that use complex layouts (like nested StackPanels with paths/icons) or contain emojis. They might just announce "Button" or read the emoji character unexpectedly.
**Action:** Always add explicit `AutomationProperties.Name` to buttons that contain icons, emojis, or complex inner layouts to ensure clear and proper screen reader announcements.
