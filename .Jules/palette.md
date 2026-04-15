## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Emojis and Complex Nested Layouts in Buttons]
**Learning:** Screen readers often announce emojis with confusing character descriptions, and they struggle with complex nested layouts in buttons (e.g., a Button containing a StackPanel with Icons and TextBlocks). This makes navigation less accessible.
**Action:** Always add `AutomationProperties.Name` to buttons containing emojis or complex nested layouts to provide a clean, descriptive label for screen readers.
