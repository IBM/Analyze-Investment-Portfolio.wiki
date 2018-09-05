# Short Name
Analyze an Investment Portfolio

# Short Description
Visually analyze your Investment Portfolio to understand your investments

# Offering Type
Emerging Technologies

# Description
Our investments including our retirement are mostly inside some blackbox of 401k or Mutual Funds, with little idea how it is contributing to the economy. If the people can have insights into their investments - on how socially responsible their investments are, which industries and countries they are invested in and have comparison with key benchmarks, they can guide their investments to the betterment of the world.  This code pattern will show how investment visualizations can be created to provide key insights into our portfolio, for creating a socially responsible portfolio.



# Author
* [Rob Seidman](https://www.ibm.com/blogs/bluemix/author/rob-seidman/)
* [Raheel Zubairy](https://www.linkedin.com/in/raheel-zubairy-36614416/)


# Code
* https://github.com/IBM/Analyze-Investment-Portfolio


# Video
*

# Try the App
* http://analyze-investment-portfolio.mybluemix.net/


# Overview
This code pattern presents methods and visualizations to analyze investment portfolios. It shows how to capture a users' true holdings including holdings part of funds, structured products, and ETFs held in the portfolio.  This data is then presented through a web interface to display the composition of a portfolio by asset classes, geographies, and industry sectors, in addition to the individual companies part of the portfolio.  The web interface also includes visualizations for “sin” investment exposure and environmental, social, and governance scoring of a portfolio when attempting to perform socially responsible investing.

When the reader has completed this pattern, they will understand how to:

* Load and retrieve data from the Investment Portfolio service
* Computes all of the exposures associated with a portfolio that may have composite investments present
* Construct a user interface with D3 graphics to display analysis



# Architecture

(In Readme)

# Flow
1. User uploads a portfolio for analysis.
2. User selects a portfolio to analyze.
3. The code pattern queries the user's portfolio, any look-through information on funds held in the user portfolio, and calculates all of the analytics necessary to present the data visually through charts and graphics

# Included components
* [Investment Portfolio](https://console.bluemix.net/catalog/services/investment-portfolio/)

# Featured technologies
* [Python](https://www.python.org/)
* [D3.js](https://d3js.org/)
* [jQuery](https://jquery.com/)
* [Carbon Design System](http://www.carbondesignsystem.com/)

# Blog(s)

Do you know what’s in your portfolio?

by Rob Seidman

Let’s say I made an investment in Company XYZ by buying their shares directly through my brokerage. I also have a set of investments in my retirement account which are primarily mutual funds, some of which count Company XYZ amongst their holdings. How much Company XYZ am I actually exposed to?

Not everyone is an institutional portfolio manager who can list their holdings off the top of their head. For those of us just passively investing for retirement, saving for our children’s education, or accruing funds for a rainy day, does that mean we’re any less entitled to a full understanding where our investments are being allocated?

This Code Pattern provides users with the ability to analyze their investment portfolios. Selecting Portfolios stored in the Investment Portfolio API, IBM’s Portfolio Management Service, users can leverage a set of reports that articulate the true holdings and concentrations of an investment portfolio by “looking-through” the funds, structured products, and ETFs held in the portfolio. This allows users to determine the true concentrations to asset classes, geographies, and industry sectors, as well as actual exposures to individual companies.

This analysis can also be performed on more modern investing themes such as investigating the “sin” investment exposure (e.g. companies dealing primarily in alcohol, fossil fuels, gambling, tobacco, military), or environmental, social, and governance scoring of a portfolio when attempting to perform socially responsible investing. Users might be surprised at what they find. With this analysis in hand, users can be empowered to make better, more-informed decisions on how to allocate their funds and invest in companies.

Check it out today!


# Related Links
https://console.bluemix.net/docs/services/InvestmentPortfolio/index.html
https://console.bluemix.net/developer/finance
https://d3js.org/
http://www.carbondesignsystem.com/

