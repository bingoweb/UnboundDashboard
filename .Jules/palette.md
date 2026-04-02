## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Button Layouts]
**Learning:** Screen readers struggle to reliably read the text content of WPF Buttons when they contain complex layout elements (like a `StackPanel` grouping a `Path` icon and a `TextBlock`). They may just announce "Button" or read the text out of context.
**Action:** Always add explicit `AutomationProperties.Name` directly on the parent `<Button>` control to ensure proper screen reader announcement for buttons with nested layouts.
