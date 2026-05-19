## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2026-05-19 - [WPF Accessibility: Complex Buttons and Emojis]
**Learning:** Buttons with complex nested layouts (e.g. StackPanel) or emojis in their content are not announced properly by screen readers. The screen reader may read the complex tree or include the emoji description.
**Action:** Always explicitly define text-only `AutomationProperties.Name` on buttons with nested layouts or emojis.
