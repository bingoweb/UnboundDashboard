## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2026-05-27 - [WPF Accessibility: Buttons with Emojis and Complex Layouts]
**Learning:** Buttons containing emojis or complex layouts (like StackPanels with paths and text) must explicitly define AutomationProperties.Name. If omitted, screen readers may announce the emojis awkwardly or fail to announce the complex layout text correctly.
**Action:** Always strip emojis and set text-only AutomationProperties.Name on the parent Button control for emoji buttons, and mirror the visible text for complex layout buttons.
