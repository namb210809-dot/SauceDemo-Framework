![Tests](https://github.com/namb210809-dot/SauceDemo-Framework/actions/workflows/tests.yml/badge.svg)

# SauceDemo Framework - Core

Framework kiá»ƒm thá»­ UI báº±ng C#, Selenium WebDriver vÃ  NUnit (.NET 8).

## Cáº¥u trÃºc
- `Pages/`: Page Object Model.
- `Tests/`: cÃ¡c test case NUnit.
- `Core/`: BasePage, DriverFactory, BaseTest.
- `Config/`: cáº¥u hÃ¬nh URL, trÃ¬nh duyá»‡t, timeout, headless.
- `Data/`: dá»¯ liá»‡u kiá»ƒm thá»­.
- `Utilities/`: tiá»‡n Ã­ch dÃ¹ng chung.

## Cháº¡y trÃªn Windows PowerShell
Má»Ÿ PowerShell táº¡i thÆ° má»¥c chá»©a file `.csproj`, sau Ä‘Ã³ cháº¡y:

```powershell
dotnet restore
dotnet test
```

Cháº¡y tuáº§n tá»±:
```powershell
dotnet test -- NUnit.NumberOfTestWorkers=0
```

Cháº¡y song song:
```powershell
dotnet test -- NUnit.NumberOfTestWorkers=4
```

Lá»c nhÃ³m Smoke:
```powershell
dotnet test --filter "Category=Smoke"
```

## Äá»•i trÃ¬nh duyá»‡t
Má»Ÿ `Config/appsettings.json`, sá»­a `Browser` thÃ nh `Chrome` hoáº·c `Firefox`.
CÃ³ thá»ƒ Ä‘á»•i `Headless` thÃ nh `true` Ä‘á»ƒ cháº¡y khÃ´ng hiá»‡n cá»­a sá»• trÃ¬nh duyá»‡t.

## Ghi chÃº
- Má»—i test táº¡o má»™t WebDriver riÃªng vÃ  Ä‘Ã³ng á»Ÿ TearDown, trÃ¡nh dÃ¹ng chung driver giá»¯a cÃ¡c test.
- Báº­t cháº¡y song song á»Ÿ cáº¥p Fixture báº±ng `[Parallelizable(ParallelScope.Fixtures)]`.
- BasePage dÃ¹ng WebDriverWait (explicit wait), khÃ´ng dÃ¹ng `Thread.Sleep`.
- Selenium Manager cá»§a Selenium 4 tá»± tÃ¬m/táº£i driver phÃ¹ há»£p trong mÃ´i trÆ°á»ng cÃ³ internet.
- Namespace dÃ¹ng thá»‘ng nháº¥t `SauceDemo_Framework_Core` vÃ  cÃ¡c namespace con theo thÆ° má»¥c.

