# rightmove-enquiries-compare
This project is an automated real-estate search and outreach pipeline designed to streamline the process of finding and applying for affordable student housing in London. By leveraging Python web scraping, geospatial API integration, and browser automation, the system eliminates the manual effort of filtering listings, calculating commute times, and contacting agents.

The project effectively transforms a fragmented search process into a data-driven workflow, ensuring that only properties meeting specific budget and proximity criteria are pursued.

# Project Files Overview
The project is structured into three functional stages, each handled by a specific script:

rightmove.ipynb (The Scraper): This is the initial data collection script. It uses Requests and BeautifulSoup to crawl Rightmove listings specifically filtered for the London region with a maximum price cap (e.g., £800 pcm). It extracts key data points such as monthly/weekly prices, addresses, and property types, saving them into a structured Excel format.

time_to_school.ipynb (The Analyzer): This script performs the "priority matching" by calculating the distance and travel duration from each scraped property to Coventry University London. It utilizes the SerpApi (Google Maps API) to automate these calculations, allowing for a quick comparison of which affordable rooms offer the best commute.

inquiry_rightmove.ipynb (The Communicator): Once a shortlist is established, this script uses Selenium to automate the inquiry process. It opens a browser, navigates to each property link, and automatically fills out the contact forms with a personalized message requesting viewings or further details, significantly increasing the speed of outreach in a competitive rental market.

rightmove_compare_enquiries.csv (The Dataset): This file serves as the central database for the project. It contains the consolidated results of the scraping and analysis, featuring columns for price, address, property link, and the calculated travel time to campus.
