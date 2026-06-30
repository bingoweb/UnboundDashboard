## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Dialog Accessibility & Keyboard Navigation]
**Learning:** WPF dialogs don't automatically map Enter/Escape to main buttons. Buttons with emojis in `Content` are announced awkwardly by screen readers.
**Action:** Always add `IsDefault="True"` to the primary submit button, `IsCancel="True"` to the close/cancel button, and set a clean `AutomationProperties.Name` on buttons containing emojis.
