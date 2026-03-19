## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Buttons with Complex Content or Emojis]
**Learning:** Buttons with emojis in their `Content` property (e.g., `Content="🔍 Bağlantıyı Test Et"`) or complex nested layouts (like a `StackPanel` containing an icon `Path` and a `TextBlock`) are often announced confusingly by screen readers. The screen reader may attempt to describe the emoji or read the internal structure poorly.
**Action:** Always explicitly set `AutomationProperties.Name` to the clean, descriptive action text (e.g., "Bağlantıyı Test Et") on buttons containing emojis or complex visual structures to ensure a concise and clear announcement.
