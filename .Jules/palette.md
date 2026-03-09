## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Layouts and Emojis in Buttons]
**Learning:** Screen readers struggle to correctly announce WPF Buttons when their content isn't a simple string but a complex layout (like a `StackPanel` combining paths/icons and text) or when they contain emojis within strings (e.g. `🔍 Test Connection`). This results in unintelligible reads (reading unicode characters or only picking up parts of complex nested layouts).
**Action:** Always define `AutomationProperties.Name` on WPF Buttons that use nested layouts for their content or include emojis in their text to guarantee screen reader users hear a clean, descriptive label for the action.
