## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-24 - [WPF Accessibility: Complex Buttons and Emojis]
**Learning:** WPF Buttons containing a nested layout (like a `StackPanel` combining an icon and a `TextBlock`) or a `Content` property including emojis (e.g., `🔍 Bağlantıyı Test Et`) are often parsed poorly by screen readers. The screen reader might announce the individual visual elements instead of a cohesive button label, or struggle to pronounce emojis naturally in Turkish.
**Action:** Always add a clean, explicit `AutomationProperties.Name` (omitting visual decorations or emojis) to any button that uses a complex nested layout or contains emojis.
