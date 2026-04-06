## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons and Emojis]
**Learning:** Screen readers struggle to correctly announce WPF buttons that contain non-text elements like emojis (e.g., "⚡ Kaydet ve Bağlan") or nested complex layouts (e.g., a `StackPanel` containing an icon `Path` and a `TextBlock`). They may read the elements out of order or fail to announce the button's purpose clearly.
**Action:** Always add an explicit `AutomationProperties.Name` to buttons containing emojis, icons, or complex nested XAML layouts to ensure a single, clear, and descriptive announcement by screen readers.
