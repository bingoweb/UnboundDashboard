## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-06-03 - WPF Dialog Keyboard Mappings
**Learning:** By default, WPF dialog buttons do not map to standard keyboard keys (Enter/Escape). This creates a poor UX where users must click buttons instead of using natural keyboard workflows.
**Action:** Always add `IsDefault="True"` to the primary submit button and `IsCancel="True"` to the close/cancel button in WPF dialogs to support intuitive keyboard navigation.
