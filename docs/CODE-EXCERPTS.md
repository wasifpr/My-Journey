# Code excerpts — MyJourney (2020)

> These are **excerpts** preserved in the original BSc final-year project presentation/blackbook. The full original source tree was not retained. API credentials that appeared in the original documentation are intentionally **not** reproduced here.

## `App.xaml.cs` — Azure client + SQLite offline sync

```csharp
using Microsoft.WindowsAzure.MobileServices;
using Microsoft.WindowsAzure.MobileServices.SQLiteStore;
using Microsoft.WindowsAzure.MobileServices.Sync;
using MyJourney.Model;
using System.Net.Http;
using Xamarin.Forms;

namespace MyJourney
{
    public partial class App : Application
    {
        public static string DatabaseLocation = string.Empty;

        public static MobileServiceClient MobileService =
            new MobileServiceClient("https://myjourneys.azurewebsites.net",
                                    new HttpClientHandler());

        public static IMobileServiceSyncTable<Post> postsTable;
        public static Users users = new Users();

        public App()
        {
            InitializeComponent();
            MainPage = new NavigationPage(new MainPage());
        }

        public App(string databaseLocation)
        {
            InitializeComponent();
            MainPage = new NavigationPage(new MainPage());
            DatabaseLocation = databaseLocation;

            var store = new MobileServiceSQLiteStore(databaseLocation);
            store.DefineTable<Post>();
            MobileService.SyncContext.InitializeAsync(store);
            postsTable = MobileService.GetSyncTable<Post>();
        }
    }
}
```

## `Home.xaml` — TabbedPage (History / Map / Profile)

```xml
<?xml version="1.0" encoding="utf-8" ?>
<TabbedPage xmlns="http://xamarin.com/schemas/2014/forms"
            xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
            xmlns:local="clr-namespace:MyJourney"
            x:Class="MyJourney.HomePage">
    <TabbedPage.ToolbarItems>
        <ToolbarItem Text="Add" Icon="add.png"
                     Command="{Binding NavCommand}" />
    </TabbedPage.ToolbarItems>

    <local:HistoryPage Title="History" Icon="home.png" />
    <local:MapPage     Title="Map"     Icon="map.png" />
    <local:ProfilePage Title="Profile" Icon="Users.png" />
</TabbedPage>
```

## `Home.xaml.cs` — ViewModel binding (MVVM)

```csharp
using MyJourney.ViewModel;
using Xamarin.Forms;
using Xamarin.Forms.Xaml;

namespace MyJourney
{
    [XamlCompilation(XamlCompilationOptions.Compile)]
    public partial class HomePage : TabbedPage
    {
        HomeVM viewModel;

        public HomePage()
        {
            InitializeComponent();
            viewModel = new HomeVM();
            BindingContext = viewModel;
        }
    }
}
```
