## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Screen Readers and Buttons with Emojis or Complex Layouts]
**Learning:** Screen readers announce buttons with complex layouts (e.g., a `StackPanel` containing an icon and text) or buttons with emojis poorly if an accessible name is not provided. They might read the emoji literally or describe the internal layout tree instead of the button's intent.
**Action:** Always explicitly define `AutomationProperties.Name` on the parent `<Button>` control when using emojis or nested complex layouts (like icons with text) to ensure clean, text-only screen reader announcements.
