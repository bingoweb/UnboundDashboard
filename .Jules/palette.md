## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-24 - [WPF Accessibility: Keyboard Navigation in Dialogs]
**Learning:** By default, WPF dialog buttons do not map to standard keyboard keys (Enter/Escape). Users relying on keyboards must manually tab to the submit or close buttons.
**Action:** Always add `IsDefault="True"` to the primary submit button and `IsCancel="True"` to the close/cancel button in WPF dialogs to support intuitive Enter/Escape key interactions.
