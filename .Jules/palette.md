## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-24 - [WPF Accessibility: Complex Layout and Emoji Buttons]
**Learning:** Screen readers struggle with complex button layouts (e.g., StackPanel with Path and TextBlock) and read out emojis, creating a poor experience.
**Action:** Always add explicit text-only `AutomationProperties.Name` to buttons with nested layouts or emojis to ensure clear screen reader announcements.
