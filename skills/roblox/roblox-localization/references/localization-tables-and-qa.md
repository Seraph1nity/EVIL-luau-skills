# Localization tables, scripting, and QA

Roblox localization tables map source content to translated values for target locales. Keep source strings stable and consistent so content can be maintained and reviewed.

Use LocalizationService and translator APIs when runtime scripts need translations beyond the normal localization workflow.

## Guidance

- Translate full contextual messages rather than concatenating sentence fragments.
- Use placeholders for player names, quantities, and dynamic values.
- Provide source-language fallback for missing translations.
- Observe locale changes when a UI must update during a session.
- Review generated translations for accuracy, tone, and gameplay meaning.
- Localize images and sounds when they contain language or culture-specific content.

## QA checklist

- Test every supported locale in Studio's localization tools.
- Check long translations, wrapping, button overflow, and truncation.
- Test right-to-left layouts where supported and relevant.
- Verify number/date formatting is locale-appropriate.
- Check fallback behavior for missing strings and localized assets.

## References

- https://create.roblox.com/docs/production/localization
- https://create.roblox.com/docs/production/localization/localize-with-scripting
- https://create.roblox.com/docs/reference/engine/classes/LocalizationService
