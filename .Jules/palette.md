## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Emojis and Complex Layouts in Buttons]
**Learning:** Screen readers will read out emojis inside buttons, which can be noisy or unhelpful. Furthermore, when buttons use complex nested layouts (like a StackPanel containing a Path and a TextBlock), screen readers might fail to announce the button's purpose clearly.
**Action:** Always add explicit `AutomationProperties.Name` to buttons containing emojis (to provide text-only announcements) and to buttons with complex internal layouts.

## 2024-05-23 - [WPF UX: Destructive Action Confirmations]
**Learning:** Actions that are disruptive (e.g., clearing caches or restarting services) should not execute immediately upon button click, as accidental clicks can cause frustration and data loss.
**Action:** Wrap disruptive `ICommand` executions with a `MessageBox.Show(..., MessageBoxButton.YesNo)` check to prompt the user for confirmation before proceeding.
