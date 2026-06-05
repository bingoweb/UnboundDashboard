## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Emojis and Nested Button Content]
**Learning:** Screen readers announce emojis directly unless overridden, and they struggle to parse text inside buttons with complex layouts (e.g., StackPanel with Path and TextBlock).
**Action:** Explicitly set `AutomationProperties.Name` on buttons with emojis (omitting the emoji) and buttons with nested layouts to ensure clean and context-rich screen reader announcements.
