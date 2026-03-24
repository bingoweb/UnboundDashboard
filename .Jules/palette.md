## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Button content overriding]
**Learning:** WPF buttons containing complex layouts (like `StackPanel` with an icon and text) or text starting with emojis can cause screen readers to fail at reading the inner text or output confusing descriptions.
**Action:** Always define `AutomationProperties.Name` directly on the parent `Button` element when using custom layouts or emojis inside the button content to ensure reliable and clean screen reader announcements.
