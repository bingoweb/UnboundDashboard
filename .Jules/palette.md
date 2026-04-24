## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Emojis and Nested Complex Layouts in Buttons]
**Learning:** Screen readers may struggle or announce unwanted content (e.g., emojis) for buttons that have nested complex layouts (like StackPanels containing Paths and TextBlocks) or strings containing emojis in their Content property.
**Action:** Always explicitly define `AutomationProperties.Name` on parent controls (e.g., `<Button>`) with a clean, text-only value when the button contains nested complex layouts or emojis, ensuring clear screen reader announcements.
