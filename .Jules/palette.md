## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Layout Buttons]
**Learning:** Buttons containing complex, nested layouts (like a StackPanel with an Icon and TextBlock) may not be reliably announced by all screen readers relying solely on their inner content. They can be treated as container elements rather than actionable buttons with a single descriptive text.
**Action:** Always add `AutomationProperties.Name` to the parent `<Button>` control when using custom or complex content templates (e.g., Icon + Text inside a StackPanel) to guarantee clear and consistent screen reader announcements.
