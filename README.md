
::: {align="center"}
# ☀️ SolarPole

### AI-Powered Rooftop Solar Potential & Investment Analysis for India

**Understand your rooftop's solar potential, estimated savings, and
payback period --- before you invest.**

[![Live
Demo](https://img.shields.io/badge/Live%20Demo-Visit%20SolarPole-orange?style=for-the-badge&logo=vercel)](https://solarpole-in.vercel.app/)
[![Made for
India](https://img.shields.io/badge/Made%20for-India-138808?style=for-the-badge)](https://solarpole-in.vercel.app/)
[![NASA
Data](https://img.shields.io/badge/Data-NASA-0B3D91?style=for-the-badge&logo=nasa)](https://power.larc.nasa.gov/)
:::

------------------------------------------------------------------------

## 🌍 Overview

SolarPole is an India-focused rooftop solar analysis platform designed
to help homeowners and businesses understand whether installing solar
panels could be a practical and financially worthwhile decision.

Using NASA solar and climate datasets alongside engineering-based solar
calculations, SolarPole estimates solar energy generation and translates
the results into understandable financial and environmental insights.

> **Our goal:** Make preliminary rooftop solar feasibility analysis
> simple, accessible, and data-informed.

🔗 **Live application:** https://solarpole-in.vercel.app/

## ✨ Key Features

-   ☀️ **Solar energy estimation** --- estimate potential annual solar
    electricity generation.
-   💰 **Savings analysis** --- understand estimated electricity-cost
    savings.
-   📊 **Investment insights** --- explore estimated return on
    investment and payback period.
-   🌱 **Environmental impact** --- estimate potential CO₂ emissions
    reduction.
-   🌍 **Climate-data foundation** --- use NASA solar/climate data as an
    input to regional analysis.
-   📱 **Accessible experience** --- present technical estimates through
    a user-friendly web interface.

*The availability and precision of individual features depend on the
current implementation and the input data provided.*

## 🧠 How It Works

``` mermaid
flowchart TD
    A[User enters location and rooftop details] --> B[Retrieve relevant solar and climate data]
    B --> C[Prepare regional and system inputs]
    C --> D[Apply solar engineering calculations]
    D --> E[Estimate energy generation]
    E --> F[Calculate savings, ROI and payback]
    F --> G[Estimate environmental impact]
    G --> H[Display results and insights]
```

## ⚙️ Solar Estimation Model

A simplified solar-energy relationship used in preliminary estimation
is:

\[ E = A `\times `{=tex}G `\times `{=tex}`\eta `{=tex}`\times `{=tex}PR
\]

Where:

  Parameter   Meaning
  ----------- ------------------------------------------------------
  `E`         Estimated energy output
  `A`         Usable rooftop / panel area, as defined by the model
  `G`         Solar irradiation over the selected period
  `η`         Solar panel efficiency
  `PR`        Performance ratio accounting for system losses

A simple payback estimate can be expressed as:

\[ `\text{Payback Period}`{=tex} =
`\frac{\text{Initial Installation Cost}}{\text{Estimated Annual Savings}}`{=tex}
\]

Actual results depend on location, roof conditions, shading, system
design, local electricity tariffs, installation costs, and applicable
incentives. SolarPole's estimates should be treated as preliminary
guidance, not a substitute for a professional site survey or engineering
design.

## 🛰️ Data Source

SolarPole uses NASA solar/climate data as part of its analysis.

-   **NASA POWER:** https://power.larc.nasa.gov/
-   **NASA Open Data:** https://data.nasa.gov/

Please consult the relevant dataset documentation and attribution
requirements when reusing or redistributing data.

## 🖼️ Screenshots

Add current screenshots of the deployed application to the repository in
`docs/screenshots/`, then update the paths below. Suggested captures:

  -----------------------------------------------------------------------------
  Main dashboard                      Solar analysis results
  ----------------------------------- -----------------------------------------
  `docs/screenshots/dashboard.png`    `docs/screenshots/analysis-results.png`

  -----------------------------------------------------------------------------

``` md
![SolarPole dashboard](docs/screenshots/dashboard.png)
![Solar analysis results](docs/screenshots/analysis-results.png)
```

## 🛠️ Technology

SolarPole is deployed on **Vercel**. Add or retain badges below only for
technologies that are actually present in the repository.

Suggested technology categories to document: - Frontend framework and
UI - Backend / serverless functions - Data processing and solar
calculation logic - AI / machine-learning components, if implemented -
Database and external APIs, if used - Hosting and deployment

## 🚀 Getting Started

The exact local setup depends on the repository's package manager,
scripts, and environment variables.

1.  Clone the repository:

    ``` bash
    git clone https://github.com/<YOUR_USERNAME>/<YOUR_REPOSITORY>.git
    cd <YOUR_REPOSITORY>
    ```

2.  Install dependencies using the package manager indicated by the
    lockfile:

    ``` bash
    npm install
    ```

3.  Create a local environment file if the project requires environment
    variables:

    ``` bash
    cp .env.example .env.local
    ```

    Add the required values from your own service accounts. Never commit
    secrets or API keys.

4.  Start the development server using the script defined in
    `package.json`:

    ``` bash
    npm run dev
    ```

5.  Open the local URL printed in your terminal.

> Before publishing this README, verify the commands and
> environment-variable names against the actual repository.

## 🇮🇳 India-Focused Opportunity

SolarPole is designed around the needs of the Indian rooftop-solar
market. Potential future improvements include:

-   State-wise electricity tariff and installation-cost assumptions
-   Relevant central and state solar incentives
-   More detailed roof-area and shading analysis
-   Improved location-specific solar estimates
-   Advanced financial scenarios and long-term projections
-   Tools for solar installers and commercial properties

These are roadmap opportunities and should not be interpreted as
features already available.

## 🗺️ Roadmap

-   [ ] Improve location-specific solar-resource estimates
-   [ ] Add transparent assumptions and calculation breakdowns
-   [ ] Integrate verified Indian tariff and incentive information
-   [ ] Explore satellite-based rooftop detection
-   [ ] Add shading and orientation analysis
-   [ ] Expand financial projections and downloadable reports
-   [ ] Explore installer and business dashboards

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome.

1.  Fork the repository.
2.  Create a feature branch: `git checkout -b feature/your-feature`
3.  Commit your changes: `git commit -m "Add: your feature"`
4.  Push the branch: `git push origin feature/your-feature`
5.  Open a Pull Request describing your changes.

For significant changes, open an issue first to discuss the proposal.

## 🔒 Responsible Use

SolarPole provides preliminary estimates for exploration and awareness.
Actual solar-system performance and financial returns depend on
site-specific conditions, equipment, installation quality, tariffs,
policies, and utility rules. Always consult a qualified solar
professional before making an installation or investment decision.

## 📄 License

No license has been specified in this README. Add a `LICENSE` file and
update this section before presenting the repository as open source.
Without an applicable license, standard copyright restrictions generally
apply.

## 🙌 Acknowledgements

-   **NASA POWER** for publicly available solar and meteorological data
    resources.
-   The open-source developer community for tools and libraries that
    make projects like SolarPole possible.

------------------------------------------------------------------------

::: {align="center"}
**Built to make rooftop solar decisions clearer for India. ☀️**

[Live Demo](https://solarpole-in.vercel.app/) · [Report an
Issue](../../issues)
:::
