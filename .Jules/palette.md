## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Screen Reader on Complex Buttons]
**Learning:** Buttons containing nested complex layouts (e.g., `StackPanel` containing icons and text) or emojis will not be announced cleanly by screen readers. The screen reader may announce internal paths or multiple messy elements instead of the button's intended purpose.
**Action:** Always explicitly define `AutomationProperties.Name` on the parent `<Button>` for icon-only buttons, buttons with emojis in `Content`, or buttons with nested layouts.
