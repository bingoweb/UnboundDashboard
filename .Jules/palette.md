## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-24 - Screen Reader Accessibility for Complex Buttons and Emojis
**Learning:** WPF buttons that contain complex nested layouts (e.g., `StackPanel` containing an icon and text) or text content with emojis are not reliably announced by screen readers out of the box. Emojis can cause cluttered or confusing announcements, and nested visual layouts may not propagate text effectively to the parent `Button`.
**Action:** Always add an explicit `AutomationProperties.Name` to the parent `Button` when it contains a complex layout or emojis. When setting this property for a button with emojis, omit the emoji from the `AutomationProperties.Name` value to ensure a clean, text-only announcement.
