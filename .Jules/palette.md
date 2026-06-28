## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2026-06-28 - [WPF Dialog Keyboard Accessibility]
**Learning:** WPF dialog buttons do not map to standard keyboard keys (Enter/Escape) by default. Without IsDefault="True" and IsCancel="True", users cannot intuitively submit or close dialogs using the keyboard, which severely impacts accessibility and standard UX expectations.
**Action:** Always explicitly define IsDefault="True" on the primary submit button and IsCancel="True" on the close/cancel button in WPF Windows/Dialogs.
