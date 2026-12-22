# ElectricalPriceCalc

A Python app that fetches electricity prices from [Nordpool](https://www.nordpoolgroup.com/) and calculates optimal charging times and energy-saving opportunities for your electric equipment.

> 🤖 **Set up with an AI assistant:** the [LLM guide](https://github.com/Pythm/Pythm_AppdaemonApps/blob/master/LLM_GUIDE.md) helps an AI assistant find your own entity ids in Home Assistant and write the configuration. This app has its own notes for the assistant in [LLM.md](LLM.md).

> ☕ **Free to use, not free to make.** If this app is useful to you, a small [donation](https://github.com/sponsors/Pythm) helps cover the costs and keeps me maintaining and developing it.

---

## 📱 Supported Platforms

This app is designed to work with [**AppDaemon**](https://github.com/AppDaemon/appdaemon) and [**Home Assistant**](https://www.home-assistant.io/).

- **Home Assistant** is a popular open-source home automation platform with extensive device integration. If you're not already using it, we recommend exploring [its website](https://www.home-assistant.io/).
- **AppDaemon** is a multi-threaded, sandboxed Python environment for writing automation apps, compatible with Home Assistant and MQTT-based systems.

---

## 🔍 How It Works

The app calculates:
- Optimal **electric vehicle charging times** based on future Nordpool prices (including taxes).
- When to **spend or save electricity** for cost efficiency.

> Originally part of [ad-ElectricalManagement](https://github.com/Pythm/ad-ElectricalManagement). This app was extracted into its own repository for easier integration into custom automation workflows. The ad-ElectricalManagement app will use this app going forward.

---

## 📦 Dependencies

Install the required packages using `requirements.txt` (`pydantic` ships with AppDaemon).

- `holidays` is always needed.
- `nordpool` is only needed with `pricearea`.
- `geopy` is only needed when `country_code` is omitted (country is then looked up from your AppDaemon latitude/longitude in the background).

- If you run Appdaemon as a Addon in HA you'll have to specify the python packages manually in configuration in the Addon and restart Appdaemon.

- If your Appdaemon install method does not handle requirements automatically:

```bash
pip install -r requirements.txt
```

---

## 🛠️ Installation & Configuration

Install this app with `git clone`. It is used by [ad-ElectricalManagement](https://github.com/Pythm/ad-ElectricalManagement) and by `appliance_home_connect` and `log_energy_usage` in [Pythm_AppdaemonApps](https://github.com/Pythm/Pythm_AppdaemonApps); each of them names this app in its own configuration and lists it under `dependencies`.

1. **Clone the repository** into your [AppDaemon](https://appdaemon.readthedocs.io/en/latest/) `apps` directory:
   ```bash
   git clone https://github.com/Pythm/ElectricalPriceCalc.git /path/to/appdaemon/apps/
   ```

2. **Choose ONE price source** and configure the app in your AppDaemon configuration file (`.yaml` or `.toml`). Examples for the other two sources are below the first one.

```yaml
electricalPriceCalc:
  module: electricalPriceCalc
  class: ElectricalPriceCalc
  pricearea: 'NO5'  # Nordpool price area (e.g., NO5, DE1)
  currency: 'NOK'   # Default: EUR
  country_code: 'NO'  # Used to fetch location data
  VAT: 1.25       # Default: 25% VAT (1.25 = 1 + 0.25)
  daytax: # Daytime electricity tax (optional)
    1: 0.4782
    2: 0.4782
    3: 0.4782
    4: 0.5986
    5: 0.5986
    6: 0.5986
    7: 0.5986
    8: 0.5986
    9: 0.5986
    10: 0.5986
    11: 0.5986
    12: 0.5986
  nighttax: # Nighttime electricity tax (optional)
    1: 0.3602
    2: 0.3602
    3: 0.3602
    4: 0.4713
    5: 0.4713
    6: 0.4713
    7: 0.4713
    8: 0.4713
    9: 0.4713
    10: 0.4713
    11: 0.4713
    12: 0.4713
  additional_tax: 0.0295
  power_support_above: 0.9125  # Threshold for power support (includes VAT) (optional)
  support_amount: 0.9          # Percentage of support (e.g., 90%) (optional)
```

Fixed price (for example Norgespris in Norway, VAT included in the price):

```yaml
electricalPriceCalc:
  module: electricalPriceCalc
  class: ElectricalPriceCalc
  fixedprice: 0.50       # per kWh, used as given
  currency: 'NOK'
  country_code: 'NO'
  daytax: 0.4613         # a number or a dict with months 1-12
  nighttax: 0.2329
  additional_tax: 0.034
```

Prices from the Home Assistant Nordpool integration (leave out `nordpool` to use the first sensor with `nordpool` in its name):

```yaml
electricalPriceCalc:
  module: electricalPriceCalc
  class: ElectricalPriceCalc
  nordpool: sensor.nordpool_kwh_no5_nok_3_10_025   # needs raw_today, raw_tomorrow, tomorrow_valid, currency
  country_code: 'NO'
  daytax: 0.4613
  nighttax: 0.2329
```

Apps that use the prices name this app in their own configuration, for example `electricalPriceApp: electricalPriceCalc` in ElectricalManagement, and list `electricalPriceCalc` under `dependencies`.

---

## 📌 Notes

- `country_code` is used to find holidays. If it is missing, the country is looked up in the background from your AppDaemon latitude/longitude. Until it is known (or if it fails) Norwegian holidays are used and a WARNING is logged.
- Configure at most one of `fixedprice`, `pricearea` or `nordpool`. Without any of them the app looks for a Home Assistant sensor with `nordpool` in its name and logs which one it picked, or a WARNING if none is found.
- `daytax` and `nighttax` must be a number or a dict covering all months 1-12. Invalid configuration is logged at ERROR and the app does not start.
- With `fixedprice` the `VAT` setting is ignored: the fixed price is used as given (Norgespris 0.50 already includes VAT). Day/night tax, `additional_tax` are still added.
- `find_times_to_spend(priceincrease, lowest_hours=None)`: an hour before a price increase only counts as a spend hour when its price is among the `lowest_hours` lowest hours of the day. Optional, default 3. ElectricalManagement passes its heater setting `low_price_max_continuous_hours` here.
- Days with 23 or 25 hours (daylight saving) produce 23 or 25 hourly slots with the correct local times.
- The daily price refresh (00:01 and 13:00) stays on local clock time across daylight-saving changes. AppDaemon's own `run_daily` drifts by an hour after a change until the app restarts, which made the 00:01 rebuild run at 23:01 and remove tomorrow's prices.
- Price fetching for `pricearea` runs in the background and is retried every 30 minutes on failure (one retry timer at a time).
- `VAT` is specified as a multiplier (e.g., 1.25 represents 25% VAT) and is applied only to the raw prices fetched with `pricearea` (default 1.25 there, 0 otherwise), before adding the other taxes. A `nordpool` sensor already includes VAT, so `VAT` is ignored there too.
- `currency` is only a label (default `EUR`); nothing is converted. With a `nordpool` sensor the sensor's own currency is used.
- Taxes and thresholds are optional and can be customized based on your region.
- Add tax per kWh from your electricity grid provider with `daytax` and `nighttax`. Night tax applies from `night_starts` to `night_ends` (default 22:00 to 06:00) on workdays and all day on weekends and hollidays. Can be a float or a dict with month number and tax like example above.
- `night_starts` and `night_ends` (optional, defaults `'22:00'` and `'06:00'`) set when the night tax period begins in the evening and ends the next morning, for example `night_starts: '20:00'` and `night_ends: '08:00'` when your grid company widens the off-peak hours. Always write them in quotes (an unquoted `22:00` is read by YAML as a number). `night_ends` must be earlier than `night_starts`. Changing them only affects prices calculated after the app restarts (it restarts by itself when you save apps.yaml).
- In Norway, we receive 90% electricity support (Strømstøtte) on electricity prices above 0.70 kr exclusive / 0.9125 kr inclusive VAT (MVA) calculated per hour. Define `power_support_above` and `support_amount` to have calculations take the support into account. Do not define if not applicable.
- In Norway, we can also choose **“Norgespris,”** a fixed‑price option. Configure the price with `fixedprice` instead of `pricearea`. If you are in an area with a fixed electricity price and only want to use [ad‑ElectricalManagement](https://github.com/Pythm/ad-ElectricalManagement) to stay below a maximum kW per‑hour usage, this setting is the right choice.
- `electricity_price_now()` and the search methods return `None` (or `(None, None, None)`) when no price is available, for example right after a restart. Between 06:00 and 15:00, without tomorrow's prices, `get_Continuous_Cheapest_Time` returns only the price: `(None, None, price)`.

---

## ✅ Contributing

Contributions are welcome! Please open an issue or submit a pull request.

---

## 🔗 Links

- [Nordpool](https://www.nordpoolgroup.com/)
- [AppDaemon Docs](https://appdaemon.readthedocs.io/en/latest/)
- [Home Assistant](https://www.home-assistant.io/)

---

### 📌 Example Use Case

```python
    ELECTRICITYPRICE = self.ADapi.get_app(self.args['electricalPriceApp'])

    price_now = ELECTRICITYPRICE.electricity_price_now()

    startAt, stopNoLaterThan, price = ELECTRICITYPRICE.get_Continuous_Cheapest_Time(
            hoursTotal = 2,
            calculateBeforeNextDayPrices = False,
            finishByHour = 7,
            startBeforePrice = 0.01, 
            stopAtPriceIncrease = 0.01
        )

    time_to_save:list = []
    time_to_save = ELECTRICITYPRICE.find_times_to_save(
        pricedrop = 0.08,
        max_continuous_hours = 12,
        on_for_minimum = 6,
        pricedifference_increase = 1.07,
        reset_continuous_hours = False,
        previous_save_hours = time_to_save
    )

    time_to_spend = ELECTRICITYPRICE.find_times_to_spend(
        priceincrease = 0.5,
        lowest_hours = 3  # Optional, default 3. The price must be among the 3 lowest hours of the day
    )
```
