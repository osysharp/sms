# Osysharp.Sms — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `EraseSmsTo(…)` → `OutgoingSms.EraseTo(…)`
  - `IsPhoneNumber(…)` → `PhoneNumber.IsValid(…)`
  - `NormalisedPhone(…)` → `PhoneNumber.Normalised(…)`
  - `SendSms(…)` → `OutgoingSms.Send(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Sms@1;`, then the calls above.
