## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2026-03-05 - [WPF Accessibility: Buttons with Complex Content or Emojis]
**Learning:** Screen readers struggle to correctly interpret buttons in WPF when their `Content` contains a nested layout (like a `StackPanel` with a `Path` and a `TextBlock`) or when the `Content` string includes emojis (e.g. `Content="🔍 Bağlantıyı Test Et"`). This leads to confusing or overly verbose announcements.
**Action:** Always add an explicit `AutomationProperties.Name` to buttons that contain complex custom layouts or emojis to ensure a clean, accurate announcement (e.g., `AutomationProperties.Name="Bağlantıyı Test Et"`).
