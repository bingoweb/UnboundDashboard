## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-24 - [WPF Dialog Keyboard Navigation]
**Learning:** By default, WPF dialog buttons do not map to standard keyboard keys (Enter/Escape). To support intuitive keyboard navigation, always add `IsDefault="True"` to the primary submit button and `IsCancel="True"` to the close/cancel button in WPF dialogs.
**Action:** Add IsDefault and IsCancel attributes to the appropriate buttons in custom WPF dialogs.
