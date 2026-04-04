## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-22 - [WPF Accessibility: Emojis and Complex Content in Buttons]
**Learning:** WPF Buttons containing emojis or nested complex layouts (such as `StackPanel` containing icons and text) do not automatically provide clean or helpful labels for screen readers. Screen readers may misinterpret or announce extraneous information like "StackPanel" or confusing unicode names.
**Action:** Always add `AutomationProperties.Name` to buttons that contain emojis or complex nested layouts to ensure a clear and concise announcement for screen reader users.
