## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons and Emojis]
**Learning:** Buttons containing complex layouts (like a StackPanel with an icon Path and a TextBlock) or decorative emojis in their `Content` property confuse screen readers. Screen readers may read the nested paths or attempt to narrate the emojis, which degrades the UX.
**Action:** Always provide explicit `AutomationProperties.Name` strings on buttons that use complex nested content or emojis to ensure a clean, accurate screen reader experience.
