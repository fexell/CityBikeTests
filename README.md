# Övning 1, Lektion 4: Mockning och integrationstester för CityBike
## Steg 5
Testet som blev rött när vi ändrade i `BookingService` är 
`BookingServiceTests.Book_BatteryExactlyAtLimit_UnlocksBike`. 
Vi behöver uppdatera testet så att det stämmer överens med den nya logiken i `BookingService`.

# Övning 1, Lektion 5: Acceptanstestning och Clean Code för CityBike

## Moment 1: Acceptanstestfall
Acceptanstestfallen finns i [`docs/acceptanstest.md`](docs/acceptanstest.md).

- Sex user stories (US1–US6) med minst två scenarier var, totalt minst tolv
- Minst ett negativt fall per user story
- Scenarierna skrivs med Given, When och Then
- Varje scenario har spårbarhet och föreslagen testnivå
- Filen avslutas med en reflektion om vilka scenarier som måste köras manuellt

## Moment 2: Clean Code
Startkoden från `Startkod_Lektion5_6.zip` ligger här:

| Fil | Plats |
|---|---|
| `ReceiptHelper.cs` | `src/CityBike.Core/` |
| `TripLogger.cs` | `src/CityBike.Core/` |
| `ReceiptHelperTests.cs` | `tests/CityBike.Tests/` |

`ReceiptHelper` förbättras stegvis och testerna ska vara gröna efter varje steg.
Hittade code smells listas i [`docs/code-smells.md`](docs/code-smells.md).

## Köra testerna
Alla tester:
```
dotnet test tests/CityBike.Tests
```

Bara testerna för `ReceiptHelper`:
```
dotnet test tests/CityBike.Tests --filter "FullyQualifiedName~ReceiptHelperTests"
```
