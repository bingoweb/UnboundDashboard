## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons and Emojis]
**Learning:** WPF Buttons containing emojis in their text or using complex nested layouts (like `StackPanel` with `Path` and `TextBlock`) do not provide clean or correct screen reader announcements automatically. Screen readers may try to read the emojis or the nested elements incorrectly.
**Action:** Always add an explicit `AutomationProperties.Name` containing clean, text-only values to the parent `Button` element when it uses emojis or complex multi-element layouts to ensure proper accessibility and screen reader support.
