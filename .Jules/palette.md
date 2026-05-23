## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Layout and Emoji Buttons]
**Learning:** Buttons with complex inner structures (like a StackPanel containing an icon and text) or buttons with emojis in their `Content` property do not inherently provide clean, concise announcements to screen readers.
**Action:** Always add `AutomationProperties.Name` to such buttons. For complex layouts, set it to the visible text. For emoji buttons, set it to the text content excluding the emojis.
