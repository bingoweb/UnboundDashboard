## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2026-06-08 - [WPF Accessibility: Complex Nested Buttons & Emojis]
**Learning:** Buttons with complex nested layouts (e.g., StackPanel with Path and TextBlock) and buttons containing emojis require explicit `AutomationProperties.Name` for clean, text-only screen reader announcements, as screen readers might announce emojis or fail to interpret nested contents intuitively.
**Action:** Always explicitly define `AutomationProperties.Name` on buttons with emojis (omitting the emojis) and buttons with complex inner structures.
