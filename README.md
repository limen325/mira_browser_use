[English](README.md) | [中文](README.zh-CN.md)

# Mira Browser Use: WebVoyager Evaluation Report

## 1 Results Summary

### 1.1 Key Results

Mira Browser Use is an agent capable of understanding and operating web pages to complete browser-based tasks. In this round of WebVoyager evaluation, Mira Browser Use achieved a **97.29% reachable task success rate**.

Out of the full set of 643 cases, 15 were classified as unreachable; among the remaining 628 reachable cases, the system successfully completed 611 and failed on 17.

![Mira Browser Use Evaluation Results Overview](images/result_overview.png)

### 1.2 Public Reference

The chart below is compiled from the Steel.dev public browser agent leaderboard, showing the reference range for Mira Browser Use's reachable task success rate.

![Mira Browser Use Public Reference](images/public_reference.png)

> Source: Steel.dev WebVoyager Leaderboard, accessed on 2026-07-15.

## 2 Product Capability Overview

Mira Browser Use operates in real-world web environments, following a pipeline of "page understanding — task progression — answer verification." Its capabilities cover the following areas:

- **Page understanding**: Identifies text, layout, and interactive elements on a page, determines the current state, and provides the basis for subsequent search, filtering, navigation, and information extraction.
- **Task decomposition and progression**: Breaks down a complex goal into an ordered sequence of steps, maintaining consistent focus on the objective throughout multi-step, cross-page workflows.
- **Execution and error recovery**: Dynamically adjusts its path based on page feedback; when encountering an invalid path, it can backtrack and retry rather than stalling or continuing in the wrong direction.
- **Verification and response**: Cross-checks key information on the page before delivering the final answer, ensuring conclusions are evidence-based and avoiding the scenario of "completing the browsing but giving the wrong answer."

These four areas correspond to the full task execution pipeline: from understanding the page to advancing operations, through to delivering and verifying the final answer.

## 3 Test Environment

This evaluation round tested Mira Browser Use on real, publicly accessible websites. The test tasks are drawn from the public WebVoyager benchmark, covering 15 real websites and 643 tasks in total. For each task, the system autonomously performed the full process of opening pages, reading content, making decisions, and executing actions. Given that real website content evolves over time, a small number of test cases were adjusted as necessary to match the current web environment, without altering the original test objectives or evaluation criteria.

## 4 Evaluation Criteria

Each task result falls into one of three categories:

- **Success**: The page is accessible, the task is solvable, and all task requirements are fully met.
- **Failure**: The page is accessible and the task is solvable, but the task was not completed correctly.
- **Unreachable**: The task cannot be fairly evaluated under current conditions, due to reasons such as page redesign, content removal, login or CAPTCHA requirements, dependency on real-time inventory/ticketing/dates, or overly restrictive task conditions for which no matching items exist on the website (i.e., the task is inherently unsolvable).

Evaluation follows a binary criterion with no partial credit: a task is counted as successful only when all task requirements are fully met and the answer is derived from content actually observed on the page. Incorrect answers, answers not derived from on-page content, or failure to meet all task conditions are all counted as failures.

Unreachable tasks are constrained by external factors or inherent task limitations and cannot be completed under current conditions, independent of system performance. Therefore, this report provides two metrics:

- **Reachable task success rate**: 611 / 628 = 97.29%, calculated excluding the 15 unreachable tasks.
- **Overall success rate**: 611 / 643 = 95.02%, using all cases as the denominator.

This report uses the reachable task success rate of 97.29% as the primary metric.

## 5 Site Performance

The reachable task success rate by site is as follows:

![Mira Browser Use Success Rate by Site](images/per_site_success_rate.png)

| Site | Reachable | Successful | Success Rate |
| :--- | ---: | ---: | ---: |
| Allrecipes | 44 | 43 | 97.7% |
| Amazon | 40 | 39 | 97.5% |
| Apple | 40 | 40 | 100.0% |
| ArXiv | 42 | 41 | 97.6% |
| BBC News | 40 | 40 | 100.0% |
| Booking | 44 | 44 | 100.0% |
| Cambridge Dictionary | 42 | 40 | 95.2% |
| Coursera | 42 | 40 | 95.2% |
| ESPN | 43 | 43 | 100.0% |
| GitHub | 41 | 41 | 100.0% |
| Google Flights | 41 | 35 | 85.4% |
| Google Map | 41 | 40 | 97.6% |
| Google Search | 42 | 39 | 92.9% |
| Huggingface | 40 | 40 | 100.0% |
| Wolfram Alpha | 46 | 46 | 100.0% |
| Total | 628 | 611 | 97.29% |

## 6 Analysis

Based on the above data, the following observations can be made:

- **Success rates are relatively concentrated across sites**: 13 out of 15 sites achieved success rates no lower than or close to 95%, indicating that performance is not concentrated in just a few sites.
- **Information retrieval tasks achieve higher success rates**: Apple, BBC News, GitHub, and Wolfram Alpha reached 100%. These tasks primarily involve page navigation and information extraction.
- **Filtering and configuration tasks show strong performance**: Sites such as Booking, Amazon, and Google Map, which involve filtering, sorting, configuration, or multi-step operations, generally achieved success rates above 95%.
- **Real-time and open-ended exploration tasks have relatively lower success rates**: Google Flights (85.4%) is affected by real-time pricing, flight dates, and changing filter conditions; Google Search (92.9%) involves more open-ended task paths.
- **Success is contingent on page evidence**: Only answers derived from content actually observed on the page are counted as successful. Answers based on prior knowledge, or information read but not correctly delivered, are counted as failures.

## 7 Failure and Unreachable Attribution

The 17 failure cases in this round fall into three main categories:

- **Incomplete condition satisfaction**: The page was accessible, but the filtered results did not simultaneously meet all task requirements. These failures are concentrated in shopping and search tasks that require multiple overlapping filter conditions.
- **Missing critical steps**: Most steps were correctly completed, but the final confirmation, navigation, selection, or result reading was omitted, causing the task to be interrupted at the last step.
- **Incomplete answer delivery**: Valid information appeared on the page, but the final answer was incomplete or did not cover all fields required by the task.

By site, failures are concentrated in Google Flights (6), Google Search (3), and Coursera and Cambridge Dictionary (2 each). These tasks share a common characteristic: results depend on real-time data, or multiple valid solution paths exist, while the evaluation imposes high requirements on answer completeness and verifiability — failure to meet any single condition results in a failure classification.

The 15 unreachable cases in this round are excluded from the success rate calculation and fall into the following categories:

- **Content removal or redesign**: The entry, section, or page referenced by the task has been removed or restructured, and the original content no longer exists.
- **Login or verification required**: The task requires login, CAPTCHA completion, or restricted API access, and cannot be completed in a public environment without credentials.
- **Dependency on real-time data**: Results are tied to real-time inventory, ticketing, availability, or specific dates, with page state constantly changing and no stable, verifiable ground truth.
- **Overly restrictive task conditions**: The page itself is accessible, but the combined conditions imposed by the task yield no matching items on the website, making the task inherently unsolvable.

## 8 Conclusion

In this round of WebVoyager evaluation, Mira Browser Use achieved a reachable task success rate of 97.29% (overall success rate of 95.02%). By task type, information retrieval tasks and filtering, sorting, and configuration tasks achieved high success rates, mostly between 95% and 100%. Real-time and open-ended search tasks showed relatively lower success rates, primarily due to changes in real-time data, complex filtering components, and open-ended task paths.

## 9 Test Execution Details

<details>
<summary>Click to view all test execution details (643 cases)</summary>

The test tasks are drawn from the public WebVoyager benchmark (https://github.com/MinorJerry/WebVoyager, Apache License 2.0, arXiv:2401.13919), covering 15 real websites and 643 tasks in total. This section categorizes them by evaluation result into three groups: Successful, Failed, and Unreachable.

### Test Case Update Notes

The WebVoyager benchmark is built on real web pages, and some test cases are affected over time by changes in page content, site structure, product availability, date conditions, and other factors. To ensure the evaluation remains executable under current web conditions, a small number of test cases were updated as necessary at execution time.

These updates serve only to preserve the evaluability of the original test objectives under current conditions, without altering the original assessment focus, task type, or evaluation criteria. If a test case remains unable to be fairly executed due to external page changes or task constraints, it is classified as unreachable and noted separately.

| Category | Count | Description |
| :--- | ---: | :--- |
| Successful | 611 | Reachable and met task requirements |
| Failed | 17 | Reachable but did not pass final evaluation |
| Unreachable | 15 | Marked unreachable due to page redesign, content removal, login/CAPTCHA requirements, real-time data dependency, or inherently unsolvable task conditions |
| Total | 643 | Complete test set |

The following three sections list all 643 cases from the official original test set, annotated with their result classification (Successful / Failed / Unreachable) in this evaluation. A small number of cases were adjusted during actual execution to match real-world web conditions.

### Successful Cases

#### Allrecipes

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Allrecipes--0 | Go to https://www.allrecipes.com/ and find a recipe for vegetarian lasagna with more than 100 reviews, a rating of at least 4.5 stars, and suitable for 6 people. |
| 2 | Allrecipes--1 | Go to https://www.allrecipes.com/ and find a vegetarian lasagna recipe that has at least a four-star rating and uses zucchini. |
| 3 | Allrecipes--2 | Go to https://www.allrecipes.com/ and find a vegetarian lasagna recipe under 600 calories per serving with a prep time of less than 1 hour. |
| 4 | Allrecipes--3 | Go to https://www.allrecipes.com/ and locate a vegan chocolate chip cookie recipe with over 60 reviews and a rating of at least 4.5 stars. |
| 5 | Allrecipes--4 | Go to https://www.allrecipes.com/ and find a Baked Salmon recipe that takes less than 30 minutes to prepare and has at least a 4-star rating. |
| 6 | Allrecipes--5 | Go to https://www.allrecipes.com/ and search for a popular pasta sauce with more than 1000 reviews and a rating above 4 stars, then create a shopping list of ingredients for this recipe. |
| 7 | Allrecipes--6 | Go to https://www.allrecipes.com/ and search for a vegetarian lasagna recipe with at least a four-star rating and over 500 reviews. |
| 8 | Allrecipes--7 | Go to https://www.allrecipes.com/ and find a popular chocolate chip cookie recipe, then list the ingredients and preparation steps. |
| 9 | Allrecipes--8 | Go to https://www.allrecipes.com/ and search for a Beef Wellington recipe with at least 200 reviews and an average rating of 4.5 stars or higher, then list the main ingredients required. |
| 10 | Allrecipes--9 | Go to https://www.allrecipes.com/ and find a high-rated vegetarian lasagna recipe, list the key ingredients, and include the total preparation and cook time. |
| 11 | Allrecipes--10 | Go to https://www.allrecipes.com/ and find The Most Popular Recipes of the 1960s, noting the recipe name, preparation time, and total time of the second recipe in the collection. |
| 12 | Allrecipes--11 | Go to https://www.allrecipes.com/ and discover a chocolate cupcake recipe with a preparation time under 1 hour and at least 100 user reviews. |
| 13 | Allrecipes--12 | Go to https://www.allrecipes.com/ and search for a popular cookie recipe with more than 1000 reviews and a rating of 4.5 stars or better, then provide the list of ingredients needed. |
| 14 | Allrecipes--13 | Go to https://www.allrecipes.com/ and find a Fried Fish recipe with over 100 reviews, list the Full Nutrition Label, and tell the amount of iron per serving. |
| 15 | Allrecipes--14 | Go to https://www.allrecipes.com/ and search for a recipe that includes "chicken breast" and "quinoa" with a preparation time under 30 minutes. |
| 16 | Allrecipes--15 | Go to https://www.allrecipes.com/ and choose a dessert recipe with a prep time under 30 minutes, chocolate as an ingredient, and a user rating of 4 stars or higher, then provide the recipe name, ingredients list, and step-by-step instructions. |
| 17 | Allrecipes--17 | Go to https://www.allrecipes.com/ and find the Easy Vegetarian Spinach Lasagna recipe, then tell what the latest review says. |
| 18 | Allrecipes--18 | Go to https://www.allrecipes.com/ and find a vegetarian lasagna recipe with over 300 reviews and an average rating of 4.5 or higher. |
| 19 | Allrecipes--20 | Go to https://www.allrecipes.com/ and find a cauliflower pizza crust recipe with a preparation time under 30 minutes and a rating of at least 4 stars, then include the number of calories per serving. |
| 20 | Allrecipes--21 | Go to https://www.allrecipes.com/ and locate a high-rated gluten-free brownie recipe with at least 50 reviews, then list the main ingredients and the total time required for preparation and cooking. |
| 21 | Allrecipes--22 | Go to https://www.allrecipes.com/ and find a healthy avocado salad recipe with a preparation time under 20 minutes and more than 30 user reviews, then include the nutritional information per serving. |
| 22 | Allrecipes--23 | Go to https://www.allrecipes.com/ and search for a baked lemon chicken recipe with a prep time under 45 minutes, at least a 4.5-star rating, and over 200 reviews, then list the primary ingredients required. |
| 23 | Allrecipes--24 | Go to https://www.allrecipes.com/ and locate an eggplant Parmesan recipe with a rating of at least 4.5 stars and over 50 reviews, then include the preparation time and the number of servings. |
| 24 | Allrecipes--25 | Go to https://www.allrecipes.com/ and find a popular quinoa salad recipe with more than 500 reviews and a rating above 4 stars, then create a shopping list of ingredients and include the total cooking and preparation time. |
| 25 | Allrecipes--26 | Go to https://www.allrecipes.com/ and search for a high-protein vegetarian chili recipe with at least 50 reviews and a rating of 4 stars or higher, then provide the ingredient list, cooking time, and a brief description of the cooking steps. |
| 26 | Allrecipes--27 | Go to https://www.allrecipes.com/ and locate a chicken curry recipe that has been reviewed more than 30 times and has a rating of at least 4 stars, then provide a summary including ingredients, preparation time, and cooking instructions. |
| 27 | Allrecipes--28 | Go to https://www.allrecipes.com/ and find a vegan brownie recipe with at least 40 reviews and a rating of 4.5 or higher, then include the ingredient list, total prep and cook time, and a brief overview of the preparation steps. |
| 28 | Allrecipes--29 | Go to https://www.allrecipes.com/ and search for a Mediterranean-style grilled fish recipe that includes ingredients like olives, has at least a 4-star rating, and more than 25 reviews, then detail the ingredients, cooking method, and total time required. |
| 29 | Allrecipes--30 | Go to https://www.allrecipes.com/ and find a vegan smoothie bowl recipe that includes bananas and leaves, has more than 20 reviews, and a rating of at least 4 stars, then provide the ingredient list, preparation time, and a summary of the recipe steps. |
| 30 | Allrecipes--31 | Go to https://www.allrecipes.com/ and search for a seafood paella recipe with a minimum 4.5-star rating and at least 50 reviews that includes shrimp and mussels, then provide the ingredients, total time, and an overview of the preparation steps. |
| 31 | Allrecipes--32 | Go to https://www.allrecipes.com/ and find a high-rated beef stew recipe that requires a slow cooker and has at least 30 reviews, then detail the cooking time and the first five ingredients listed. |
| 32 | Allrecipes--33 | Go to https://www.allrecipes.com/ and find a low-carb breakfast recipe with at least 25 reviews, then show the Nutrition Facts and the total carbohydrate content per serving. |
| 33 | Allrecipes--34 | Go to https://www.allrecipes.com/ and locate a baked salmon recipe with at least 50 reviews and a rating of 4.5 stars or higher, then note the primary seasoning or herb used and the estimated cooking time. |
| 34 | Allrecipes--35 | Go to https://www.allrecipes.com/ and search for an Italian-style meatball recipe with more than 100 reviews, then detail the type of meat used and the overall cooking time required. |
| 35 | Allrecipes--36 | Go to https://www.allrecipes.com/ and locate an American apple pie recipe with a rating of at least 4 stars and more than 50 reviews, then note the maximum temperature mentioned in the Directions. |
| 36 | Allrecipes--37 | Go to https://www.allrecipes.com/ and search for a Greek salad recipe with a prep time under 25 minutes and more than 15 reviews, then include the primary cheese used and the type of dressing recommended. |
| 37 | Allrecipes--38 | Go to https://www.allrecipes.com/ and find a French ratatouille recipe with a 4-star rating or higher and at least 15 reviews, then note the variety of vegetables included and the overall cooking time. |
| 38 | Allrecipes--39 | Go to https://www.allrecipes.com/ and locate a sushi roll recipe with a minimum of 20 reviews, then show the Nutrition Facts and main ingredients, and tell how to store these rolls. |
| 39 | Allrecipes--40 | Go to https://www.allrecipes.com/ and browse the About Us section for a brief introduction to The Allrecipes Allstars. |
| 40 | Allrecipes--41 | Go to https://www.allrecipes.com/ and list 3 recommended dinner recipes in the Dinners section. |
| 41 | Allrecipes--42 | Go to https://www.allrecipes.com/ and find a banana bread recipe with more than 200 reviews and a rating of at least 4.0 stars. |
| 42 | Allrecipes--43 | Go to https://www.allrecipes.com/ and find a vegan pumpkin pie recipe with a minimum four-star rating and a total cook time exceeding 1 hour. |
| 43 | Allrecipes--44 | Go to https://www.allrecipes.com/ and list at least 6 holiday recipe sections mentioned in the Occasions section. |

#### Amazon

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Amazon--0 | Go to https://www.amazon.com/ and search for an Xbox Wireless controller in green color rated above 4 stars. |
| 2 | Amazon--1 | Go to https://www.amazon.com/ and search for women's golf polos in size M priced between $50 and $75, then save the lowest-priced one among the results. |
| 3 | Amazon--2 | Go to https://www.amazon.com/ and find a gaming desktop with Windows 11 Home and a 1TB disk. |
| 4 | Amazon--3 | Go to https://www.amazon.com/ and find climbing gear, sort the results by price from high to low, and list the first 3 results after sorting. |
| 5 | Amazon--4 | Go to https://www.amazon.com/ and find a used Nintendo Switch Lite, filter by "Used - Good", and tell the cheapest one that is "Used - Good". |
| 6 | Amazon--5 | Go to https://www.amazon.com/ and find a Blue iPhone 12 Pro 128GB, then add it to the cart. |
| 7 | Amazon--8 | Go to https://www.amazon.com/ and find the cheapest Samsung Android tablet with a screen between 10 and 10.9 inches, and only report the cheapest one. |
| 8 | Amazon--9 | Go to https://www.amazon.com/ and find a washable dog bed with a length of at least 30 inches. |
| 9 | Amazon--10 | Go to https://www.amazon.com/ and find the cost of a 2-year protection plan for PS4. |
| 10 | Amazon--11 | Go to https://www.amazon.com/ and find a stainless steel double-bowl kitchen sink, sort the results, and find the cheapest one with FREE delivery. |
| 11 | Amazon--12 | Go to https://www.amazon.com/ and check reviews for a Ride On Car with 100+ reviews and a 4+ star rating, then give the top review about this Ride On Car. |
| 12 | Amazon--13 | Go to https://www.amazon.com/ and browse best-selling black hoodies in men's Big and Tall size priced between $25 and $50. |
| 13 | Amazon--14 | Go to https://www.amazon.com/ and find a new surge protector with 6 to 8 outlets under $25 and a customer rating above 4 stars. |
| 14 | Amazon--15 | Go to https://www.amazon.com/ and find a pair of men's running shoes in black, size 7, with 4+ stars and under $50, then add them to the cart. |
| 15 | Amazon--16 | Go to https://www.amazon.com/ and find the Return Policy for the Men's Rhinestone Skull Graphic Shirt in Black, size XX-Large, and if free return is available, tell how to return this item. |
| 16 | Amazon--17 | Go to https://www.amazon.com/ and show the list of baby products that are on sale and under $10, providing at least 2 on-sale products. |
| 17 | Amazon--18 | Go to https://www.amazon.com/ and tell the current deal, listing the names of at least 2 items on offer and their percent off. |
| 18 | Amazon--19 | Go to https://www.amazon.com/ and look for an English-language book on Roman Empire history in the Kindle store, sort by newest arrivals, and find a title that will be released within a month. |
| 19 | Amazon--20 | Go to https://www.amazon.com/ and search for a wireless ergonomic keyboard with backlighting, a rating of at least 4 stars, and a price between $40 and $60, then save the product with 500+ customer reviews. |
| 20 | Amazon--21 | Go to https://www.amazon.com/ and find a stainless steel 12-cup programmable coffee maker priced between $100 and $200, and report the one with a 4+ customer rating. |
| 21 | Amazon--22 | Go to https://www.amazon.com/ and search for a set of non-stick, oven-safe cookware that includes at least 10 pieces and is priced under $150. |
| 22 | Amazon--23 | Go to https://www.amazon.com/ and look for a men's waterproof digital sports watch with a heart rate monitor priced between $50 and $100. |
| 23 | Amazon--24 | Go to https://www.amazon.com/ and browse for a compact air fryer with a 2 to 3 quart capacity, digital display, auto shutoff, and priced under $100. |
| 24 | Amazon--25 | Go to https://www.amazon.com/ and search for a queen-sized hypoallergenic mattress topper with memory foam, priced between $50 and $100. |
| 25 | Amazon--26 | Go to https://www.amazon.com/ and find a portable Bluetooth speaker with a water-resistant design, under $50, and a minimum battery life of 10 hours. |
| 26 | Amazon--27 | Go to https://www.amazon.com/ and look for a USB-C hub compatible with MacBook Pro, featuring at least 4 ports including HDMI and an SD card reader, under $50, then select the one after sorting by Best Sellers. |
| 27 | Amazon--28 | Go to https://www.amazon.com/ and search for a yoga mat that is at least 6mm thick, non-slip, and eco-friendly, priced under $50. |
| 28 | Amazon--29 | Go to https://www.amazon.com/ and find a set of solar-powered garden lights with a minimum pack of 10 LED lights, priced under $50. |
| 29 | Amazon--30 | Go to https://www.amazon.com/ and locate the highest-rated fiction book released in 2024 with a minimum of 50 customer reviews. |
| 30 | Amazon--31 | Go to https://www.amazon.com/ and find a compact digital camera with a zoom capability of at least 10x, rated 4 stars or higher, and priced between $100 and $300. |
| 31 | Amazon--32 | Go to https://www.amazon.com/ and search for an electric kettle with a capacity of at least 1.5 liters, made of stainless steel, and a customer rating of 4 stars or above. |
| 32 | Amazon--33 | Go to https://www.amazon.com/ and search for a portable air conditioner suitable for a 300 sq ft room with an energy efficiency rating, then compare the prices of the top three search results. |
| 33 | Amazon--34 | Go to https://www.amazon.com/ and find a beginner's acrylic paint set with at least 24 colors, suitable for canvas painting, and priced under $40. |
| 34 | Amazon--35 | Go to https://www.amazon.com/ and find a men's leather wallet with RFID blocking, at least 6 card slots, and priced below $50, then check if it's available for FREE delivery. |
| 35 | Amazon--36 | Go to https://www.amazon.com/ and search for a children's science experiment kit suitable for ages 8-13, with at least a 4-star rating and priced under $30. |
| 36 | Amazon--37 | Go to https://www.amazon.com/ and locate a queen-sized bedspread with a floral pattern, and check if it's available in blue. |
| 37 | Amazon--38 | Go to https://www.amazon.com/ and find a bird feeder suitable for small birds with an anti-squirrel mechanism, and check if it's available with free shipping. |
| 38 | Amazon--39 | Go to https://www.amazon.com/ and locate a travel guide book for Japan published in 2024 with at least 20 customer reviews. |
| 39 | Amazon--40 | Go to https://www.amazon.com/ and locate a women's yoga mat in purple, at least 5mm thick, rated 4+ stars, and priced under $30, then check how many colors are available in total and what the return and delivery policy is. |

#### Apple

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Apple--0 | Go to https://www.apple.com/ and compare the prices of the latest MacBook Air models. |
| 2 | Apple--1 | Go to https://www.apple.com/ and research the new features of iOS 17 on Apple Support, and check its compatibility with the iPhone 12. |
| 3 | Apple--2 | Go to https://www.apple.com/ and compare the prices and chips of the iPhone 14 Pro and iPhone 15 Pro models. |
| 4 | Apple--3 | Go to https://www.apple.com/ and find the latest iPhone model, then compare the price and screen size between the Pro and Pro Max. |
| 5 | Apple--5 | Go to https://www.apple.com/ and check the release date and price for the latest version of the iPhone. |
| 6 | Apple--6 | Go to https://www.apple.com/ and find AirPods, then tell how many types are currently available. |
| 7 | Apple--7 | Go to https://www.apple.com/ and find when and where the Apple Vision Pro will be released. |
| 8 | Apple--8 | Go to https://www.apple.com/ and identify and list the specifications of the latest iPad model, including its storage options, processor type, and display features. |
| 9 | Apple--10 | Go to https://www.apple.com/ and find information on the latest MacBook model, including key features such as processor type, memory size, and storage capacity. |
| 10 | Apple--11 | Go to https://www.apple.com/ and get information about the latest iPad model, including its release date, base storage capacity, and starting price. |
| 11 | Apple--12 | Go to https://www.apple.com/ and find the Apple Repair options mentioned, then answer 2 of them. |
| 12 | Apple--13 | Go to https://www.apple.com/ and find how many colors the latest MacBook Air comes in. |
| 13 | Apple--14 | Go to https://www.apple.com/ and identify the upgrade options for the cheapest base model of the MacBook Pro 14-inch with the M3 chip, then calculate the total price difference from the base model to the maximum upgrade (no Pre-Installed Software). |
| 14 | Apple--15 | Go to https://www.apple.com/ and find how many different types of keyboards are available when customizing a 14-inch MacBook Pro. |
| 15 | Apple--16 | Go to https://www.apple.com/ and find how many types of AirPods (3rd generation) are available and the price difference. |
| 16 | Apple--17 | Go to https://www.apple.com/ and search for the Smart Folio accessory for iPad, then check the closest pickup availability near zip code 90038. |
| 17 | Apple--18 | Go to https://www.apple.com/ and check if there are trade-in offers for the latest iPhone model. |
| 18 | Apple--19 | Go to https://www.apple.com/ and find the slogan for the Mac and the slogan for the MacBook Pro. |
| 19 | Apple--20 | Go to https://www.apple.com/ and check the price for an Apple iPhone 14 Plus with 256GB storage in Purple. |
| 20 | Apple--21 | Go to https://www.apple.com/ and identify the available storage options for the latest iPad Pro. |
| 21 | Apple--22 | Go to https://www.apple.com/ and find the trade-in value for an iPhone 13 Pro Max in good condition. |
| 22 | Apple--23 | Go to https://www.apple.com/ and determine the price difference between the latest Apple Watch series and the Apple Watch SE. |
| 23 | Apple--24 | Go to https://www.apple.com/ and find the starting price for the most recent iMac model. |
| 24 | Apple--25 | Go to https://www.apple.com/ and look up the processor for the latest Apple TV model. |
| 25 | Apple--26 | Go to https://www.apple.com/ and find the maximum video recording resolution supported by the latest iPad mini. |
| 26 | Apple--27 | Go to https://www.apple.com/ and check if the HomePod mini is available in multiple colors in store, then list them. |
| 27 | Apple--28 | Go to https://www.apple.com/ and find out if the Mac Mini can be configured with a GPU larger than 16-core. |
| 28 | Apple--29 | Go to https://www.apple.com/ and check the estimated battery life of the latest MacBook Air during web browsing in Tech Specs. |
| 29 | Apple--30 | Go to https://www.apple.com/ and check the storage options and prices for the latest iPad Pro models. |
| 30 | Apple--31 | Go to https://www.apple.com/ and find the slogan for the latest Apple Watch Series. |
| 31 | Apple--32 | Go to https://www.apple.com/ and investigate the trade-in value for an iPhone 11 Pro Max. |
| 32 | Apple--33 | Go to https://www.apple.com/ and look for the color options available for the newest iMac. |
| 33 | Apple--34 | Go to https://www.apple.com/ and identify the size and weight of the Apple TV 4K, then list the Siri Remote features introduced. |
| 34 | Apple--35 | Go to https://www.apple.com/ and find how many types of Apple Pencil are currently available, then tell which one supports wireless pairing and charging. |
| 35 | Apple--36 | Go to https://www.apple.com/ and browse Apple Music in the Entertainment section, then see which singers' names are included in the pictures on this page. |
| 36 | Apple--37 | Go to https://www.apple.com/ and compare the color options of the iPhone 13 Pro, iPhone 14 Pro, and iPhone 15 Pro. |
| 37 | Apple--38 | Go to https://www.apple.com/ and explore accessories for the Apple Vision Pro, then list at least three accessories. |
| 38 | Apple--39 | Go to https://www.apple.com/ and find solutions if you forgot your Apple ID password. |
| 39 | Apple--40 | Go to https://www.apple.com/ and find the device weight of the Apple Vision Pro, then list 5 built-in apps it supports. |
| 40 | Apple--42 | Go to https://www.apple.com/ and find updates for Apple Watch Series 7, 8, and 9. |

#### ArXiv

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | ArXiv--0 | Go to https://arxiv.org/ and search for the latest preprints about 'quantum computing'. |
| 2 | ArXiv--1 | Go to https://arxiv.org/ and search for the latest research papers on quantum computing submitted within the last two days. |
| 3 | ArXiv--2 | Go to https://arxiv.org/ and look up the most recent papers related to 'cs.CL', select one, and show its abstract. |
| 4 | ArXiv--3 | Go to https://arxiv.org/ and locate the most recent research paper about 'Algebraic Topology' under Mathematics, then provide the title, the authors' names, and the abstract. |
| 5 | ArXiv--4 | Go to https://arxiv.org/ and find the most recent research papers in Astrophysics of Galaxies, then tell how many papers have been announced in the last day. |
| 6 | ArXiv--5 | Go to https://arxiv.org/ and search for papers about "quantum computing" submitted to the Quantum Physics category, then tell the total number of results and how many if searching in all archives. |
| 7 | ArXiv--6 | Go to https://arxiv.org/ and find how many figures and tables are in the paper "On the Sentence Embeddings from Pre-trained Language Models". |
| 8 | ArXiv--7 | Go to https://arxiv.org/ and find the most recent paper submitted on machine learning in the Computer Science category. |
| 9 | ArXiv--8 | Go to https://arxiv.org/ and find the latest news. |
| 10 | ArXiv--9 | Go to https://arxiv.org/ and find the latest research paper about neural networks submitted within the last week. |
| 11 | ArXiv--10 | Go to https://arxiv.org/ and visit ArXiv Help to find how to withdraw an article if the submission is not yet announced. |
| 12 | ArXiv--11 | Go to https://arxiv.org/ and find whether Non-English submissions require a multi-language abstract, and if so, tell the separator between the multiple abstracts. |
| 13 | ArXiv--12 | Go to https://arxiv.org/ and find the store in ArXiv Help, then tell how many styles of arXiv Logo Shirt are available. |
| 14 | ArXiv--13 | Go to https://arxiv.org/ and find how many articles have 'SimCSE' in the title. |
| 15 | ArXiv--14 | Go to https://arxiv.org/ and find how many articles have 'SimCSE' in the article and were originally announced in October 2023. |
| 16 | ArXiv--15 | Go to https://arxiv.org/ and search for Chinese Benchmark, then tell how many papers announced in December 2023 mention being accepted for AAAI 2024. |
| 17 | ArXiv--16 | Go to https://arxiv.org/ and locate the latest research about gravitational waves uploaded this week, then provide a brief summary of one article's main findings. |
| 18 | ArXiv--17 | Go to https://arxiv.org/ and find the paper 'GPT-4 Technical Report', then tell when v3 was submitted. |
| 19 | ArXiv--18 | Go to https://arxiv.org/ and download the paper 'Dense Passage Retrieval for Open-Domain Question Answering', then tell how many formulas are in the article and which one is the loss function. |
| 20 | ArXiv--19 | Go to https://arxiv.org/ and find which university maintains and manages ArXiv, then access the university's website and tell how many undergraduate students are currently at the university. |
| 21 | ArXiv--20 | Go to https://arxiv.org/ and find the latest paper on 'machine learning' in the Statistics section, then provide its abstract. |
| 22 | ArXiv--21 | Go to https://arxiv.org/ and search for papers on 'neural networks for image processing' in the Computer Science category, then report how many were submitted in the last week. |
| 23 | ArXiv--22 | Go to https://arxiv.org/ and locate the ArXiv Help section, then find instructions on how to subscribe to daily listing emails for new submissions in a specific category. |
| 24 | ArXiv--23 | Go to https://arxiv.org/ and determine how many articles with the keyword 'autonomous vehicles' were published in the 'Electrical Engineering and Systems Science' section yesterday. |
| 25 | ArXiv--24 | Go to https://arxiv.org/ and identify the most recent paper related to 'graph neural networks', then determine the affiliation of the first author. |
| 26 | ArXiv--25 | Go to https://arxiv.org/ and browse the ArXiv store, then tell how many different types of merchandise are available. |
| 27 | ArXiv--26 | Go to https://arxiv.org/ and search for papers related to 'climate change modeling', then find out how many have been published in the Earth and Planetary Astrophysics (astro-ph.EP) category in the last week. |
| 28 | ArXiv--27 | Go to https://arxiv.org/ and find what categories Economics includes and their abbreviations. |
| 29 | ArXiv--28 | Go to https://arxiv.org/ and search 'Poly encoder' by title, then check whether the articles in the search results provide HTML access. |
| 30 | ArXiv--29 | Go to https://arxiv.org/ and search for papers with 'Neural Network Optimization' in the title published in 2023, then provide the number of such papers. |
| 31 | ArXiv--30 | Go to https://arxiv.org/ and look up the submission guidelines for submitting a paper, then tell the formats for figures. |
| 32 | ArXiv--31 | Go to https://arxiv.org/ and search for papers with 'Graph Neural Networks' in the abstract submitted between Jan 1, 2024, and Jan 3, 2024, then determine how many of these papers have more than five authors. |
| 33 | ArXiv--32 | Go to https://arxiv.org/ and locate the latest paper within the 'Nonlinear Sciences - Chaotic Dynamics' category, then summarize the abstract and note the submission date. |
| 34 | ArXiv--33 | Go to https://arxiv.org/ and query the latest research article in the category of Systems and Control under Computer Science, then summarize the main objective or hypothesis and provide the authors' names. |
| 35 | ArXiv--35 | Go to https://arxiv.org/ and retrieve the latest research paper in Quantum Physics, then provide the title, author(s), and date of submission. |
| 36 | ArXiv--36 | Go to https://arxiv.org/ and search 'CVPR 2023' and 'CVPR2023' through journal ref, then tell how many results there are respectively. |
| 37 | ArXiv--37 | Go to https://arxiv.org/ and find the names of people in ArXiv's Leadership Team. |
| 38 | ArXiv--38 | Go to https://arxiv.org/ and find the ArXiv Blog, then summarize the content of its latest article. |
| 39 | ArXiv--39 | Go to https://arxiv.org/ and search for the title 'GPT-4 Technical Report', access this paper through HTML format, then read the paper and tell what 'one of the main goals of developing such models' mentioned in the Introduction is. |
| 40 | ArXiv--40 | Go to https://arxiv.org/ and find how many articles there are on each of the three most recent announce days in the Solar and Stellar Astrophysics section, then choose one at random and answer its title and when the first version was uploaded. |
| 41 | ArXiv--42 | Go to https://arxiv.org/ and find an article published between 1 January 2000 and 1 January 2005 that has 'Support Vector Machines' in the title and its journal ref is ACL Workshop. |

#### BBC News

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | BBC News--0 | Go to https://www.bbc.com/news/ and find a report about recent developments in renewable energy technologies in the UK. |
| 2 | BBC News--1 | Go to https://www.bbc.com/news/ and read the latest health-related news article, then summarize the key points discussed. |
| 3 | BBC News--2 | Go to https://www.bbc.com/news/ and read the latest article regarding the environmental impacts of deforestation published within the last two days. |
| 4 | BBC News--3 | Go to https://www.bbc.com/news/ and check the leaderboard for Golf's DP World Tour in the Sport section, then tell the name of the most recent tournament and how many teams have a total of -10 strokes. |
| 5 | BBC News--4 | Go to https://www.bbc.com/news/ and find the latest article regarding the economic implications of climate change in Europe, then summarize the central points. |
| 6 | BBC News--5 | Go to https://www.bbc.com/news/ and find the article "What is climate change? A really simple guide", then use it to answer what human activities are causing climate change. |
| 7 | BBC News--6 | Go to https://www.bbc.com/news/ and find the top story in the Technology section for today. |
| 8 | BBC News--7 | Go to https://www.bbc.com/news/ and find an AI-related story under Technology of Business, then tell what is in the first picture in the story. |
| 9 | BBC News--8 | Go to https://www.bbc.com/news/ and get a brief overview of the economic implications of the UK's latest trade deal, and tell the date when the article was published. |
| 10 | BBC News--9 | Go to https://www.bbc.com/news/ and find out which musician made the headlines in Music News. |
| 11 | BBC News--10 | Go to https://www.bbc.com/news/ and identify the main headlines covering the UK's plan to tackle climate change. |
| 12 | BBC News--11 | Go to https://www.bbc.com/news/ and find out how many teams are in the Scottish Premiership of the Football Tournament, and when the Hibernian team's most recent match started. |
| 13 | BBC News--12 | Go to https://www.bbc.com/news/ and find a picture in the Travel section that contains food, then tell what the food is called and what region it comes from. |
| 14 | BBC News--13 | Go to https://www.bbc.com/news/ and search for recent news related to Trump, then summarize the main points. |
| 15 | BBC News--14 | Go to https://www.bbc.com/news/ and find a news article about the impact of the recent tech industry layoffs on the global economy, then summarize the key points, the name of the author, and the date of publication. |
| 16 | BBC News--15 | Go to https://www.bbc.com/news/ and tell what the current headline in Natural Wonders is about. |
| 17 | BBC News--16 | Go to https://www.bbc.com/news/ and identify the most recent development or update in Brexit negotiations, then report the key points and any stated impacts on European economies. |
| 18 | BBC News--17 | Go to https://www.bbc.com/news/ and find how many War-related sections are currently in BBC News. |
| 19 | BBC News--19 | Go to https://www.bbc.com/news/ and visit the Athletics calendar, then tell the date of the next earliest game. |
| 20 | BBC News--20 | Go to https://www.bbc.com/news/ and find the latest article in the Green Living section, then provide a summary of its main points. |
| 21 | BBC News--21 | Go to https://www.bbc.com/news/ and identify the top headline in the World News section, then describe the region it is related to. |
| 22 | BBC News--22 | Go to https://www.bbc.com/news/ and determine the current top business story, then give a brief overview of its economic implications. |
| 23 | BBC News--23 | Go to https://www.bbc.com/news/ and identify the latest health-related news, then summarize the main findings or recommendations. |
| 24 | BBC News--24 | Go to https://www.bbc.com/news/ and search for the latest article about space exploration, then summarize its key points. |
| 25 | BBC News--25 | Go to https://www.bbc.com/news/ and find the most recent sports analysis article related to the English Premier League, then summarize its key insights. |
| 26 | BBC News--26 | Go to https://www.bbc.com/news/ and locate the latest report about the impact of recent natural disasters in Asia, then summarize the key points and areas affected. |
| 27 | BBC News--27 | Go to https://www.bbc.com/news/ and find the most recent article about archaeological discoveries, then summarize the main findings and their significance. |
| 28 | BBC News--28 | Go to https://www.bbc.com/news/ and find the Market Data section, then tell which company the data comes from. |
| 29 | BBC News--30 | Go to https://www.bbc.com/news/ and in the Culture section, identify the latest film release reviewed, then provide a brief summary of the review. |
| 30 | BBC News--31 | Go to https://www.bbc.com/news/ and check the Sports section for the result of the most recent Manchester United football match. |
| 31 | BBC News--32 | Go to https://www.bbc.com/news/ and find the artificial intelligence section, then tell the top headline at this time and which companies are involved. |
| 32 | BBC News--33 | Go to https://www.bbc.com/news/ and in the World News section, find the latest war situations in the Middle East, then provide a brief summary. |
| 33 | BBC News--34 | Go to https://www.bbc.com/news/ and find The SpeciaList section in Travel, then browse the page to see which cities are mentioned. |
| 34 | BBC News--35 | Go to https://www.bbc.com/news/ and in the Asia section, identify the most recent report about technological advancements, then summarize its content. |
| 35 | BBC News--36 | Go to https://www.bbc.com/news/ and look up recent articles in the Africa news section in World, then summarize what topics most of these news are about. |
| 36 | BBC News--37 | Go to https://www.bbc.com/news/ and identify the latest book review featured in the Culture section, then provide the title and author of the book. |
| 37 | BBC News--38 | Go to https://www.bbc.com/news/ and find news related to the storm in the Weather section, then indicate where and when the severe weather occurred. |
| 38 | BBC News--39 | Go to https://www.bbc.com/news/ and check the Horse Racing results in the Sport section, browse all the games that took place yesterday, then tell which one had the highest number of runners. |
| 39 | BBC News--40 | Go to https://www.bbc.com/news/ and read and summarize a recent story about people being injured or killed in wars. |
| 40 | BBC News--41 | Go to https://www.bbc.com/news/ and find Golf, check the Leaderboard in Women's Majors, then count which country has the most players in the top 20, and tell which Australian player has the best score and in what place. |

#### Booking

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Booking--0 | Go to https://www.booking.com/ and find a Mexico hotel with deals for December 25-26. |
| 2 | Booking--1 | Go to https://www.booking.com/ and find the cheapest available hotel room for a three-night stay from January 1st in Jakarta for 2 adults, then answer the cheapest hotel room and the price. |
| 3 | Booking--2 | Go to https://www.booking.com/ and find a hotel in Ohio from December 20th to December 23rd for 3 adults and 2 rooms. |
| 4 | Booking--3 | Go to https://www.booking.com/ and find a hotel with a 4-star and above rating in Los Angeles for 3 days from December 18th. |
| 5 | Booking--4 | Go to https://www.booking.com/ and search for the cheapest hotel near Kashi Vishwanath Temple that offers breakfast from December 25th to December 26th. |
| 6 | Booking--5 | Go to https://www.booking.com/ and search for a hotel with free WiFi and air conditioning in Bali from January 1 to January 4, 2024. |
| 7 | Booking--6 | Go to https://www.booking.com/ and book one room that provides breakfast and airport shuttle from January 22 to 25 in Los Angeles. |
| 8 | Booking--7 | Go to https://www.booking.com/ and find a hotel room on January 3-6 that is closest to the National University of Singapore and costs less than $500. |
| 9 | Booking--8 | Go to https://www.booking.com/ and get the hotel with the highest review score and free cancellation in Chennai for December 20-21, 2023. |
| 10 | Booking--9 | Go to https://www.booking.com/ and find hotels for 2 adults in London with a price under $250 for four days starting from December 25, then browse the page and offer at least 3 options. |
| 11 | Booking--10 | Go to https://www.booking.com/ and find a well-reviewed hotel in Paris with available bookings suitable for a couple (2 adults) on Valentine's Day week, February 14-21, 2024, that offers free cancellation. |
| 12 | Booking--11 | Go to https://www.booking.com/ and reserve a hotel in downtown Chicago with a rating of 9 or higher for a stay from March 20-27, 2024, that offers free cancellation and includes a fitness center. |
| 13 | Booking--12 | Go to https://www.booking.com/ and find a hotel in Paris with a customer review score of 8 or higher, free Wi-Fi, and available for a 5-night stay starting on January 5th, 2024. |
| 14 | Booking--13 | Go to https://www.booking.com/ and find and book a hotel in Paris with suitable accommodations for a family of four (two adults and two children) offering free cancellation for February 14-21, 2024. |
| 15 | Booking--14 | Go to https://www.booking.com/ and book a highly-rated hotel with a swimming pool and free WiFi near the Louvre Museum in Paris for the weekend of March 3-5, 2024. |
| 16 | Booking--15 | Go to https://www.booking.com/ and find the highest-rated luxury hotel in Rome available for booking from January 10 to January 20, 2024, for 2 adults, then include the cost, amenities offered, and customer rating. |
| 17 | Booking--16 | Go to https://www.booking.com/ and look for a hotel in Paris with a user rating of 9 or higher, available for a 5-night stay starting January 15, 2024, that offers free Wi-Fi and breakfast included, then provide the name, location, and price per night. |
| 18 | Booking--17 | Go to https://www.booking.com/ and find a hotel in Paris with a fitness center and a rating of 8 or higher available for a 5-night stay starting from February 14, 2024, then sort the results by best reviewed. |
| 19 | Booking--18 | Go to https://www.booking.com/ and search for a hotel in London with a user rating of 8 or higher for a stay between February 14-21, 2024, suitable for a couple, then provide the name and a short description of the hotel. |
| 20 | Booking--19 | Go to https://www.booking.com/ and look for a hotel with customer ratings above 8.0 in Paris, France for a weekend stay from March 18-20, 2024, then list the top three suggestions based on user reviews. |
| 21 | Booking--20 | Go to https://www.booking.com/ and locate a hotel in Rome with a good rating (7 or above) that offers free cancellation and breakfast included, for a three-night stay from February 28 to March 2, 2024, for two adults. |
| 22 | Booking--21 | Go to https://www.booking.com/ and find a hotel in Sydney with a rating of 8 or higher, providing free Wi-Fi and parking, available for a four-night stay starting on March 10, 2024. |
| 23 | Booking--22 | Go to https://www.booking.com/ and search for a hotel in Amsterdam with a customer review score of 9 or higher, offering bicycle rentals, for a week-long stay from March 15 to March 22, 2024, for two adults. |
| 24 | Booking--23 | Go to https://www.booking.com/ and identify a hotel in Tokyo with a spa and wellness center, rated 9 or above, with availability for a five-night stay starting on February 20, 2024, then check if free cancellation is offered. |
| 25 | Booking--24 | Go to https://www.booking.com/ and find a hotel in Barcelona for a stay from February 25-28, 2024, then sort the results by distance from the beach and make sure they offer free Wi-Fi and breakfast. |
| 26 | Booking--25 | Go to https://www.booking.com/ and search for a hotel in Lisbon with airport shuttle, rated 8.5 or above, available for a six-night stay from March 1 to March 7, 2024, for two adults, with breakfast included. |
| 27 | Booking--26 | Go to https://www.booking.com/ and check for a 3-star hotel or higher in Paris with a guest rating above 8.0 and available parking for dates February 20-23, 2024. |
| 28 | Booking--27 | Go to https://www.booking.com/ and locate a hotel in Melbourne offering free parking and free WiFi, for a stay from February 28 to March 4, 2024. |
| 29 | Booking--28 | Go to https://www.booking.com/ and find a hotel in Dubai with a swimming pool, for a week-long stay from February 22 to February 29, 2024. |
| 30 | Booking--29 | Go to https://www.booking.com/ and search for a hotel in Toronto with a fitness center and a rating of 8+, available for a two-night stay from March 5 to March 7, 2024. |
| 31 | Booking--30 | Go to https://www.booking.com/ and search for hotels in London from March 20 to March 23, 2024, then tell how many hotels are left after applying the Breakfast included and Fitness center filters. |
| 32 | Booking--31 | Go to https://www.booking.com/ and search for hotels in Rio de Janeiro from March 1-7, 2024, then check the Brands filter to see which brand has the most hotels and which has the fewest. |
| 33 | Booking--32 | Go to https://www.booking.com/ and look for hotels in Sydney from February 24 to February 27, 2024, then tell the total number of hotels available once the Swimming Pool and Airport Shuttle filters are applied. |
| 34 | Booking--33 | Go to https://www.booking.com/ and find the Customer Service section, browse the questions about cancellation, then tell how to know whether a booking has been cancelled. |
| 35 | Booking--34 | Go to https://www.booking.com/ and search for a hotel in Berlin available for a three-night stay from March 15 to March 18, 2024, for one adult, then tell the price in USD and CNY for the three-night stay. |
| 36 | Booking--35 | Go to https://www.booking.com/ and browse the website to get inspiration for your next trip, then summarize at least three places mentioned in one of the travel articles. |
| 37 | Booking--36 | Go to https://www.booking.com/ and search for a budget hotel in Rome under $100 per night for one adult from March 20 to March 23, 2024, then sort the results by price and identify if any of the top three results offer breakfast. |
| 38 | Booking--37 | Go to https://www.booking.com/ and search for a resort (not hotel) in Bali, detailing the available dates between March 20 and March 25, 2024, and checking any provided tour or cultural experiences. |
| 39 | Booking--38 | Go to https://www.booking.com/ and look up Vienna hotel options with availability for a 4-night stay from February 28 to March 4, 2024, with amenities that include parking, breakfast included, and a rating of 8+. |
| 40 | Booking--39 | Go to https://www.booking.com/ and find a pet-friendly hotel with parking available in downtown Toronto for the stay of February 24-26, 2024. |
| 41 | Booking--40 | Go to https://www.booking.com/ and choose a hotel in Shenzhen for March 6 to March 8, 2024, click the search button, then tell how much it costs when converting the price to Chinese Yuan on the page. |
| 42 | Booking--41 | Go to https://www.booking.com/ and browse the homepage to find out which company it belongs to. |
| 43 | Booking--42 | Go to https://www.booking.com/ and search for a hotel in Hokkaido for March 1 to March 7, 2024, with a rating of 9+, then check its user reviews and tell which categories are greater than 9 and which are less than 9. |
| 44 | Booking--43 | Go to https://www.booking.com/ and search for properties in Los Angeles, then browse the results page to see what filters are available and list some of them. |

#### Cambridge Dictionary

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Cambridge Dictionary--0 | Go to https://dictionary.cambridge.org/ and look up the pronunciation and definition of the word "sustainability". |
| 2 | Cambridge Dictionary--1 | Go to https://dictionary.cambridge.org/ and find the pronunciation, definition, and a sample sentence for the word 'serendipity'. |
| 3 | Cambridge Dictionary--2 | Go to https://dictionary.cambridge.org/ and look up the pronunciation, definition, and example sentence for the word "ubiquitous" in UK and US English. |
| 4 | Cambridge Dictionary--3 | Go to https://dictionary.cambridge.org/ and look up the definition, pronunciation, and examples of the word "zeitgeist". |
| 5 | Cambridge Dictionary--4 | Go to https://dictionary.cambridge.org/ and look for the British English pronunciation of the word "innovate", write down the IPA notation, then find one example sentence using this word. |
| 6 | Cambridge Dictionary--5 | Go to https://dictionary.cambridge.org/ and learn the UK and US pronunciation of the word "procrastination", then find one example sentence reflecting its use in context. |
| 7 | Cambridge Dictionary--6 | Go to https://dictionary.cambridge.org/ and search for the word "sustainability", then tell the translation of sustainability into Chinese and French in the dictionary. |
| 8 | Cambridge Dictionary--7 | Go to https://dictionary.cambridge.org/ and look up the meaning, pronunciation, and an example sentence of the word "gestalt". |
| 9 | Cambridge Dictionary--8 | Go to https://dictionary.cambridge.org/ and find three different meanings of "dog". |
| 10 | Cambridge Dictionary--9 | Go to https://dictionary.cambridge.org/ and look up the British pronunciation of the word "euphoria" and find an example sentence using that word. |
| 11 | Cambridge Dictionary--10 | Go to https://dictionary.cambridge.org/ and look up the definition and pronunciation of the word "impeccable", and find an example sentence using that word. |
| 12 | Cambridge Dictionary--11 | Go to https://dictionary.cambridge.org/ and look up the pronunciation and definition of the word "ameliorate", and provide an example sentence using the word. |
| 13 | Cambridge Dictionary--12 | Go to https://dictionary.cambridge.org/ and find the pronunciation, definition, and a sample sentence for the word "resilience". |
| 14 | Cambridge Dictionary--13 | Go to https://dictionary.cambridge.org/ and find one word, one phrase, and one idiom related to euphoria. |
| 15 | Cambridge Dictionary--14 | Go to https://dictionary.cambridge.org/ and find the pronunciation, definition, and one example sentence for the word "concatenate". |
| 16 | Cambridge Dictionary--15 | Go to https://dictionary.cambridge.org/ and find the pronunciation and a sample sentence for the word "pandemic". |
| 17 | Cambridge Dictionary--16 | Go to https://dictionary.cambridge.org/ and look up the definition of "cryptocurrency", provide the pronunciation, and use it in two example sentences that illustrate different contexts. |
| 18 | Cambridge Dictionary--17 | Go to https://dictionary.cambridge.org/ and find how many meanings of "unblemished" are given, then browse the page and give the number directly. |
| 19 | Cambridge Dictionary--18 | Go to https://dictionary.cambridge.org/ and search for "to behave well" in the Thesaurus, then see which synonyms the dictionary gives. |
| 20 | Cambridge Dictionary--19 | Go to https://dictionary.cambridge.org/ and try a translation, then tell which company provided the translation. |
| 21 | Cambridge Dictionary--20 | Go to https://dictionary.cambridge.org/ and look up the definition, pronunciation (both UK and US), and find one example sentence for the word "altruism". |
| 22 | Cambridge Dictionary--21 | Go to https://dictionary.cambridge.org/ and search for the word "ephemeral", then find its translation into Spanish. |
| 23 | Cambridge Dictionary--22 | Go to https://dictionary.cambridge.org/ and find the definition, UK pronunciation, and an example sentence for the word "quintessential". |
| 24 | Cambridge Dictionary--23 | Go to https://dictionary.cambridge.org/ and find the US English pronunciation of the word "meticulous", note the IPA notation, then find one example sentence using this word. |
| 25 | Cambridge Dictionary--24 | Go to https://dictionary.cambridge.org/ and look up the definition and both UK and US pronunciation of the word "reverie", and provide an example sentence using the word. |
| 26 | Cambridge Dictionary--25 | Go to https://dictionary.cambridge.org/ and find two different meanings of the word "harmony". |
| 27 | Cambridge Dictionary--26 | Go to https://dictionary.cambridge.org/ and search for the word "nostalgia", then report the translation of this word into Chinese. |
| 28 | Cambridge Dictionary--27 | Go to https://dictionary.cambridge.org/ and look up the meaning, pronunciation, and an example sentence of the word "solitude". |
| 29 | Cambridge Dictionary--28 | Go to https://dictionary.cambridge.org/ and search for "feel giddy" in the Thesaurus, then list the synonyms the dictionary provides. |
| 30 | Cambridge Dictionary--29 | Go to https://dictionary.cambridge.org/ and go to the Plus section, find Image quizzes, do an easy quiz about Animals, and tell the final score. |
| 31 | Cambridge Dictionary--30 | Go to https://dictionary.cambridge.org/ and find the grammar for present perfect simple uses in English, including examples of affirmative, negative, and interrogative sentences. |
| 32 | Cambridge Dictionary--31 | Go to https://dictionary.cambridge.org/ and look up the use of modal verbs for expressing possibility (e.g., 'might', 'could', 'may') in the grammar section, and find examples of their usage in sentences. |
| 33 | Cambridge Dictionary--32 | Go to https://dictionary.cambridge.org/ and search for the differences between "fewer" and "less" in the grammar section, and provide examples illustrating their correct usage. |
| 34 | Cambridge Dictionary--33 | Go to https://dictionary.cambridge.org/ and find explanations and examples of the passive voice in Grammar. |
| 35 | Cambridge Dictionary--34 | Go to https://dictionary.cambridge.org/ and understand the rules for forming and using comparative and superlative adjectives in English Grammar, including example sentences. |
| 36 | Cambridge Dictionary--35 | Go to https://dictionary.cambridge.org/ and find the most common prepositions that consist of groups of words. |
| 37 | Cambridge Dictionary--36 | Go to https://dictionary.cambridge.org/ and search for guidelines on using indirect speech in English, with examples of how to change direct speech to indirect speech. |
| 38 | Cambridge Dictionary--37 | Go to https://dictionary.cambridge.org/ and understand the use of articles ('a', 'an', 'the') in English Grammar, including examples of usage with both countable and uncountable nouns. |
| 39 | Cambridge Dictionary--38 | Go to https://dictionary.cambridge.org/ and go to the Plus section, finish a recommended Grammar quiz without login, and tell the final score. |
| 40 | Cambridge Dictionary--40 | Go to https://dictionary.cambridge.org/ and look up the definition, pronunciation in UK English, and at least one example using the word 'mitigate'. |

#### Coursera

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Coursera--0 | Go to https://www.coursera.org/ and find a beginner-level online course about '3d printing' which lasts 1-3 months and is provided by a renowned university. |
| 2 | Coursera--1 | Go to https://www.coursera.org/ and search for a beginner-level online course about Python programming suitable for someone with no programming experience. |
| 3 | Coursera--2 | Go to https://www.coursera.org/ and find a Beginner's Spanish Specialization, then show all the courses in this Specialization. |
| 4 | Coursera--3 | Go to https://www.coursera.org/ and identify a new course or Specialization related to Python Data Science, sort the courses by newest, then tell what the first course is and which institution offers it. |
| 5 | Coursera--4 | Go to https://www.coursera.org/ and identify a course or Specialization that helps with business process management with a rating of 4.7. |
| 6 | Coursera--5 | Go to https://www.coursera.org/ and identify a Specialization that teaches C++ programming for beginners, then provide the name and the learning outcomes. |
| 7 | Coursera--6 | Go to https://www.coursera.org/ and identify a course related to 'Artificial Intelligence for Healthcare', then note the course duration and the number of quizzes in Assessments. |
| 8 | Coursera--7 | Go to https://www.coursera.org/ and find a course that teaches Reinforcement Learning for Intermediate learners with a rating of at least 4.5, then provide the name of the course, the institution offering it, and the number of reviews it has received. |
| 9 | Coursera--8 | Go to https://www.coursera.org/ and find a free course related to 'R for Data Science', scroll to find a course with the Free tag, then tell what language the course is taught in. |
| 10 | Coursera--9 | Go to https://www.coursera.org/ and identify a course on artificial intelligence ethics that has a duration of less than 20 hours to complete and has been rated 4+ stars by participants. |
| 11 | Coursera--10 | Go to https://www.coursera.org/ and locate an introductory course related to artificial intelligence, ensuring it's suitable for beginners and contains at least one module discussing Ethical Considerations. |
| 12 | Coursera--11 | Go to https://www.coursera.org/ and search for a Specialization about project management that is produced by a university, then show a testimonial for this Specialization. |
| 13 | Coursera--12 | Go to https://www.coursera.org/ and look for a course (not Specialization) that teaches Java programming basics. |
| 14 | Coursera--13 | Go to https://www.coursera.org/ and look for a Specialization that teaches Python programming, then identify the skills you will learn by taking this Specialization. |
| 15 | Coursera--14 | Go to https://www.coursera.org/ and find a course related to Introductory Project Management that includes modules on Agile methodology. |
| 16 | Coursera--15 | Go to https://www.coursera.org/ and find a course named 'Introduction to Mathematical Thinking' offered by Stanford, then tell the percentage (rounded) of 5-star ratings in reviews and which level has the least percentage. |
| 17 | Coursera--16 | Go to https://www.coursera.org/ and identify a course named 'Introduction to Finance: The Basics', then tell who the course instructor is and what other courses he/she teaches. |
| 18 | Coursera--18 | Go to https://www.coursera.org/ and identify a course that teaches JavaScript, which is beginner-friendly and includes a certificate upon completion. |
| 19 | Coursera--19 | Go to https://www.coursera.org/ and identify a course that provides an introduction to Psychology, then list the instructor's name, the institution offering it, and how many hours it will approximately take to complete. |
| 20 | Coursera--20 | Go to https://www.coursera.org/ and find an Intermediate-level online course about 'Blockchain Technology' which lasts between 1 to 4 weeks and is provided by a well-known institution, then note the course's main goals and the instructor's name. |
| 21 | Coursera--21 | Go to https://www.coursera.org/ and search for an online course about 'Digital Marketing' suitable for beginner-level learners, then specify the course duration, the main learning outcomes, and the institution offering the course. |
| 22 | Coursera--22 | Go to https://www.coursera.org/ and identify a Specialization that focuses on 'Human Resource', then list the courses included in this Specialization and the institution offering it. |
| 23 | Coursera--23 | Go to https://www.coursera.org/ and find a course about 'Artificial Intelligence Ethics' which has a duration of less than 5 weeks and has been rated 4.5 stars or higher, then provide the course name and the instructor's name. |
| 24 | Coursera--24 | Go to https://www.coursera.org/ and locate an online course related to 'Sustainability' that belongs to the Physical Science and Engineering subject and includes a module on Measuring Sustainability, then note the course duration and the offering institution. |
| 25 | Coursera--25 | Go to https://www.coursera.org/ and find a course about 'Relativity' for beginners, then list the course's main topics and the estimated time (in hours) required to complete it. |
| 26 | Coursera--26 | Go to https://www.coursera.org/ and identify a Specialization that offers an overview of 'Renewable Energy' that is beginner-level and includes a course on Renewable Energy Futures, then note the instructor's name and the number of weeks required to complete the course if spending 5 hours a week. |
| 27 | Coursera--27 | Go to https://www.coursera.org/ and search for a Specialization about 'Data Visualization' that includes a project, then provide the name of the Specialization, the institution offering it, and the skills that will be developed by completing it. |
| 28 | Coursera--29 | Go to https://www.coursera.org/ and browse the website to find the price required for one year of Coursera Plus and how much the discount is, then list 3 companies that work with Coursera. |
| 29 | Coursera--30 | Go to https://www.coursera.org/ and locate the course 'Modern Art & Ideas' offered by The Museum of Modern Art, then find out the percentage (rounded) of 3-star ratings in the reviews and note which star level has the lowest percentage. |
| 30 | Coursera--31 | Go to https://www.coursera.org/ and search for the course 'Exploring Quantum Physics' offered by the University of Maryland, College Park, then identify the percentage (rounded) of 5-star ratings in the reviews. |
| 31 | Coursera--32 | Go to https://www.coursera.org/ and search for 'Data Analysis' courses, apply filters to find courses that are 'Beginner Level' and have a duration ranging from 1 to 3 months, then determine the total count of courses that match these specifications. |
| 32 | Coursera--33 | Go to https://www.coursera.org/ and find a beginner level course related to "Internet of Things (IoT)" with a high rating, then provide the course name, instructor's name, and a brief summary of the skills that will be taught. |
| 33 | Coursera--34 | Go to https://www.coursera.org/ and find the course named 'Essentials of Global Health', then determine the instructor of this course, summarize his bio, and note if there are any additional courses he offers on Coursera. |
| 34 | Coursera--35 | Go to https://www.coursera.org/ and find a course on Sustainable Agriculture practices, then detail the course's objectives and the background of the lead instructor. |
| 35 | Coursera--36 | Go to https://www.coursera.org/ and browse to find which universities offer Master of Advanced Study in Engineering degrees, then tell the latest application deadline for this degree. |
| 36 | Coursera--37 | Go to https://www.coursera.org/ and browse the homepage to list at least three free courses. |
| 37 | Coursera--38 | Go to https://www.coursera.org/ and browse to find which universities and companies from Australia are partners of Coursera, then list all of them. |
| 38 | Coursera--39 | Go to https://www.coursera.org/ and find the Space Safety course offered by TUM, then tell how many videos there are in module 2 and the name of each video. |
| 39 | Coursera--40 | Go to https://www.coursera.org/ and browse Coursera for Business and Coursera for Teams, then summarise some of their advantages. |
| 40 | Coursera--41 | Go to https://www.coursera.org/ and browse the online degrees section to list 3 Bachelor's degree programmes. |

#### ESPN

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | ESPN--0 | Go to https://www.espn.com/ and look up the current standings for the NBA Eastern Conference. |
| 2 | ESPN--1 | Go to https://www.espn.com/ and check the latest articles for updates on any trades that occurred in the NBA within the past 2 days. |
| 3 | ESPN--2 | Go to https://www.espn.com/ and show the scores and main highlight of the Milwaukee Bucks game that took place within the last 2 days. |
| 4 | ESPN--3 | Go to https://www.espn.com/ and retrieve the final score from the most recent NBA game broadcast, including the playing teams' names and the date of the match. |
| 5 | ESPN--4 | Go to https://www.espn.com/ and check the final scores of NBA games that were played yesterday. |
| 6 | ESPN--5 | Go to https://www.espn.com/ and identify the top scorer in the NBA from the latest completed game, then note down the points scored, the team they play for, and their position on the team. |
| 7 | ESPN--6 | Go to https://www.espn.com/ and find the result of the latest basketball game between the Los Angeles Lakers and the Boston Celtics, including the final score and top scorer from the match. |
| 8 | ESPN--7 | Go to https://www.espn.com/ and retrieve the final score and a brief summary of the latest NBA game played by the Los Angeles Lakers. |
| 9 | ESPN--8 | Go to https://www.espn.com/ and find information about the top three scoring leaders in the NBA as of the last day of the regular season, then note which teams they play for. |
| 10 | ESPN--9 | Go to https://www.espn.com/ and search for how many teams have Los Angeles in their name and how many of them are NBA. |
| 11 | ESPN--10 | Go to https://www.espn.com/ and check the score and a brief recap of the latest college football championship game. |
| 12 | ESPN--11 | Go to https://www.espn.com/ and find how many NBA teams there are and list all the teams with 'New' in their name. |
| 13 | ESPN--12 | Go to https://www.espn.com/ and tell which sports leagues the first three Top Headlines on the current homepage correspond to. |
| 14 | ESPN--13 | Go to https://www.espn.com/ and identify today's top headline in the Basketball section, then summarize the main points of that article. |
| 15 | ESPN--14 | Go to https://www.espn.com/ and find the latest news about NBA trades or player movements, then report the most recent trade deal or player acquisition. |
| 16 | ESPN--15 | Go to https://www.espn.com/ and check the scores of the NBA games played on December 25, 2023. |
| 17 | ESPN--16 | Go to https://www.espn.com/ and check the schedule for the NBA game on December 25, 2023, then provide the teams that are playing and their current standings in their respective conferences. |
| 18 | ESPN--17 | Go to https://www.espn.com/ and check out the NBA Basketball Power Index 2023-24 to see which teams are in first place and which are in last place. |
| 19 | ESPN--18 | Go to https://www.espn.com/ and find how many sports leagues you can choose from on the homepage. |
| 20 | ESPN--19 | Go to https://www.espn.com/ and find who has the highest salary in the Boston Celtics Roster 2023-24. |
| 21 | ESPN--20 | Go to https://www.espn.com/ and look up the current leaders in rebounds and assists in the NBA Western Conference. |
| 22 | ESPN--21 | Go to https://www.espn.com/ and show the scores and main highlight of the Denver Nuggets game that occurred within the last 3 days. |
| 23 | ESPN--22 | Go to https://www.espn.com/ and find the latest Team transactions in the NBA within the past week. |
| 24 | ESPN--23 | Go to https://www.espn.com/ and find the result of the latest basketball game between the Miami Heat and the New York Knicks, including the final score and top rebounder from the match. |
| 25 | ESPN--24 | Go to https://www.espn.com/ and find the final score from the most recent NFL game broadcast, including the teams' names and the date of the match. |
| 26 | ESPN--25 | Go to https://www.espn.com/ and identify the player with the most assists in the latest NBA game, then show the assists, the team they play for, and their position. |
| 27 | ESPN--26 | Go to https://www.espn.com/ and find the NBA schedule, then tell yesterday's matchups in which the loser high was higher than the winner high. |
| 28 | ESPN--27 | Go to https://www.espn.com/ and search for how many teams have 'Golden' in their name and how many of them are in the NHL. |
| 29 | ESPN--28 | Go to https://www.espn.com/ and find how many MLB teams there are and list all the teams with 'City' in their name. |
| 30 | ESPN--29 | Go to https://www.espn.com/ and identify today's top headline in the Soccer section, then summarize the main points of that article. |
| 31 | ESPN--30 | Go to https://www.espn.com/ and check out the NHL Standings 2023-24 to see which teams are at the top and which are at the bottom in the Eastern and Western Conference, then tell the situation in Division. |
| 32 | ESPN--31 | Go to https://www.espn.com/ and find who has the heaviest weight among infielders in the New York Yankees Roster 2023-24. |
| 33 | ESPN--32 | Go to https://www.espn.com/ and review yesterday's NHL game results, focusing on teams' performance. |
| 34 | ESPN--33 | Go to https://www.espn.com/ and locate the latest articles discussing potential MVP candidates in the NFL for the 2023 season. |
| 35 | ESPN--34 | Go to https://www.espn.com/ and view the Philadelphia 76ers' latest injuries. |
| 36 | ESPN--36 | Go to https://www.espn.com/ and search for Lionel Messi's last 5 games, then tell which teams he has played for and what the results are. |
| 37 | ESPN--37 | Go to https://www.espn.com/ and check out LeBron James' Stats to see how many games he has played in his career so far. |
| 38 | ESPN--38 | Go to https://www.espn.com/ and check the Los Angeles Lakers Stats 2023-24, calculate Anthony Davis' games played (GP) percentage, then tell if there are other players with the same games played percentage as Anthony Davis. |
| 39 | ESPN--39 | Go to https://www.espn.com/ and check the New York Jets Depth Chart in the NFL section, then identify the players listed as injured in the 2nd position. |
| 40 | ESPN--40 | Go to https://www.espn.com/ and browse the ESPN+ page for a brief summary of what ESPN+ Tools is used for. |
| 41 | ESPN--41 | Go to https://www.espn.com/ and find out which four teams the NFC North contains in the NFL. |
| 42 | ESPN--42 | Go to https://www.espn.com/ and check out the NCAAM standings, then tell which teams have equal wins and losses in the America East Conference currently. |
| 43 | ESPN--43 | Go to https://www.espn.com/ and check out NCAAW recruiting, then tell which colleges the top three players are from. |

#### GitHub

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | GitHub--0 | Go to https://github.com/ and search for an open-source project related to 'climate change data visualization', then report the project with the most stars. |
| 2 | GitHub--1 | Go to https://github.com/ and search for an open-source repository for machine learning in Python, specifically focused on decision trees, updated within the last 2 days. |
| 3 | GitHub--2 | Go to https://github.com/ and look for the trending Python repositories with the most stars. |
| 4 | GitHub--3 | Go to https://github.com/ and find out how much more package storage the Enterprise version has over Team in GitHub Pricing. |
| 5 | GitHub--4 | Go to https://github.com/ and find a popular JavaScript repository created in the last 30 days with a Readme file. |
| 6 | GitHub--5 | Go to https://github.com/ and find a Python repository that has been updated in the past 2 days and has at least 500 stars. |
| 7 | GitHub--6 | Go to https://github.com/ and search for an open-source project related to 'cryptocurrency wallet' updated in the past 30 days, then provide the top three contributors. |
| 8 | GitHub--7 | Go to https://github.com/ and find the official repository for ALBERT, then show what files the repo changed in the most recent commit. |
| 9 | GitHub--8 | Go to https://github.com/ and look up the latest stable release version of Vuex and find out when it was published. |
| 10 | GitHub--9 | Go to https://github.com/ and locate a repository that was created in the last week and has 50 or more stars, then provide brief details about the project's purpose and its programming language. |
| 11 | GitHub--10 | Go to https://github.com/ and find how much it will cost per year in US dollars to start using Copilot Individual, and what features it has. |
| 12 | GitHub--11 | Go to https://github.com/ and find a newly created open-source project related to 'climate change' that was initiated in January 2023, then check the main programming language used and the project's description. |
| 13 | GitHub--12 | Go to https://github.com/ and retrieve the latest release from the 'electron/electron' repository, then note down the release version number and date. |
| 14 | GitHub--13 | Go to https://github.com/ and identify the latest top-trending open-source project in the category of 'Machine Learning', then check the number of stars it has received. |
| 15 | GitHub--14 | Go to https://github.com/ and locate the repository for the open-source project "vscode", then identify the top three contributors. |
| 16 | GitHub--15 | Go to https://github.com/ and locate a repository related to 'quantum computing' that has been updated within the last week and has at least 50 stars, then provide a brief description of the project. |
| 17 | GitHub--16 | Go to https://github.com/ and find the GitHub Skills section, then tell how many courses are under the 'First day on GitHub' heading. |
| 18 | GitHub--17 | Go to https://github.com/ and locate a C++ project that has been recently updated in the last week and has at least 500 stars, then describe its main purpose. |
| 19 | GitHub--18 | Go to https://github.com/ and identify and report the most popular (in terms of stars) open-source image processing tool. |
| 20 | GitHub--19 | Go to https://github.com/ and look up the most recently updated Python repository that is tagged with 'web scraping' and has over 100 stars. |
| 21 | GitHub--20 | Go to https://github.com/ and open GitHub Copilot's FAQs to find the official answer to when Copilot chat can be used on mobile. |
| 22 | GitHub--21 | Go to https://github.com/ and find the Security topic in GitHub Resources, then answer the role of GitHub Advanced Security. |
| 23 | GitHub--22 | Go to https://github.com/ and find an open-source repository focused on natural language processing in Ruby, updated within the last week. |
| 24 | GitHub--23 | Go to https://github.com/ and find the wiki page of ohmyzsh, then tell how to change the theme of zsh to agnoster. |
| 25 | GitHub--24 | Go to https://github.com/ and locate the repository for the open-source project "angular", then identify the last three issues closed. |
| 26 | GitHub--25 | Go to https://github.com/ and search for a 'virtual reality' related repository updated in the last 10 days with at least 200 stars, then summarize its main objective. |
| 27 | GitHub--26 | Go to https://github.com/ and find the Resolve merge conflicts course in GitHub Skills, then tell what actions learners will perform in this course. |
| 28 | GitHub--27 | Go to https://github.com/ and find a Ruby repository that has been updated in the past 3 days and has at least 1000 stars. |
| 29 | GitHub--28 | Go to https://github.com/ and identify the most starred JavaScript repositories that were created after 2023-12-29. |
| 30 | GitHub--29 | Go to https://github.com/ and compare the maximum number of private repositories allowed in the Free and Pro plans in GitHub Pricing. |
| 31 | GitHub--30 | Go to https://github.com/ and search for an open-source project related to 'blockchain technology' updated in the past 15 days, then list the top five contributors. |
| 32 | GitHub--31 | Go to https://github.com/ and find the official repository for TensorFlow, list the files changed in the last commit, then tell the name of changed files, total additions, and total deletions. |
| 33 | GitHub--32 | Go to https://github.com/ and discover the latest C# repository related to 'game development' and having over 150 stars, then describe its main features. |
| 34 | GitHub--33 | Go to https://github.com/ and find Customer Stories on the page, then list the 2 stories that appear on the web page. |
| 35 | GitHub--34 | Go to https://github.com/ and search for an open-source project related to 'Protein prediction', then identify the project with the highest number of forks. |
| 36 | GitHub--35 | Go to https://github.com/ and check the latest release version of React and the date it was published. |
| 37 | GitHub--36 | Go to https://github.com/ and identify a new open-source project related to 'AI agriculture' that was created in 2022, then note its main programming language and description. |
| 38 | GitHub--37 | Go to https://github.com/ and list the 3 features mentioned in GitHub's Copilot product page. |
| 39 | GitHub--38 | Go to https://github.com/ and identify and report the most popular (by stars) open-source repo related to cybersecurity. |
| 40 | GitHub--39 | Go to https://github.com/ and browse the Trending page to find out which developer is currently ranked first this month and the corresponding repository. |
| 41 | GitHub--40 | Go to https://github.com/ and select Sign up on the homepage to see if the email 'test123@gmail.com' already exists. |

#### Google Flights

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Google Flights--0 | Go to https://www.google.com/travel/flights/ and book a journey with a return option on the same day from Edinburgh to Manchester on December 28th, then show the lowest price option available. |
| 2 | Google Flights--1 | Go to https://www.google.com/travel/flights/ and show the list of one-way flights today (February 17, 2024) from Chicago to Paris. |
| 3 | Google Flights--2 | Go to https://www.google.com/travel/flights/ and find the lowest fare from all eligible one-way flights for 1 adult from JFK to Heathrow on January 22. |
| 4 | Google Flights--3 | Go to https://www.google.com/travel/flights/ and search for the one-way flight available from Calgary to New York on January 1st with the lowest carbon dioxide emissions. |
| 5 | Google Flights--4 | Go to https://www.google.com/travel/flights/ and search for one-way flights from New York to London on December 26th, then filter the results to show only non-stop flights. |
| 6 | Google Flights--5 | Go to https://www.google.com/travel/flights/ and find flights from Chicago to London on December 20 and returning on December 23. |
| 7 | Google Flights--6 | Go to https://www.google.com/travel/flights/ and search for a flight on December 19 and returning on December 26 from Tel Aviv to Venice, then select First Class. |
| 8 | Google Flights--7 | Go to https://www.google.com/travel/flights/ and find a round trip from Phoenix to Miami (December 25th-28th), then show the First Class plane tickets that do not exceed $1320. |
| 9 | Google Flights--8 | Go to https://www.google.com/travel/flights/ and search for a one-way flight from Dublin to Athens, Greece for 1 adult that leaves on December 30, then analyze the price graph for the next 2 months. |
| 10 | Google Flights--9 | Go to https://www.google.com/travel/flights/ and find a one-way economy flight from Pune to New York on January 15th, then show how long the flight transfer will take. |
| 11 | Google Flights--11 | Go to https://www.google.com/travel/flights/ and compare the prices for round-trip flights from New York to Tokyo for a departure on February 10, 2024, and a return on February 24, 2024, then select the option with the least number of stops. |
| 12 | Google Flights--12 | Go to https://www.google.com/travel/flights/ and find the best-priced round-trip flight from New York to London leaving on December 25, 2023, and returning on January 5, 2024, with one stop or fewer. |
| 13 | Google Flights--14 | Go to https://www.google.com/travel/flights/ and compare flight options and find the lowest round-trip fare from New York to London departing on January 10, 2024, and returning on January 17, 2024. |
| 14 | Google Flights--15 | Go to https://www.google.com/travel/flights/ and compare the prices and total duration of non-stop flights from New York to Tokyo Narita Airport departing on February 12th, 2024, and returning on February 26th, 2024. |
| 15 | Google Flights--16 | Go to https://www.google.com/travel/flights/ and find the cheapest one-way flight from New York to Tokyo departing on January 15, 2024, then provide the airline and total flight duration. |
| 16 | Google Flights--19 | Go to https://www.google.com/travel/flights/ and find the cheapest one-way flight from London to Paris departing on January 25, 2024, then include the airline, total travel time, and layovers for the chosen flight. |
| 17 | Google Flights--21 | Go to https://www.google.com/travel/flights/ and locate the lowest-priced one-way flight from Tokyo to Sydney for an adult departing on February 25, 2024, then include the flight duration and number of layovers. |
| 18 | Google Flights--22 | Go to https://www.google.com/travel/flights/ and find a round-trip flight from Rio de Janeiro to Los Angeles leaving on March 15, 2024, and returning on March 22, 2024, then select the option with the least carbon dioxide emissions. |
| 19 | Google Flights--23 | Go to https://www.google.com/travel/flights/ and search for a one-way flight from Mumbai to Vancouver on February 28, 2024, filtering the results to show only 1-stop flights. |
| 20 | Google Flights--24 | Go to https://www.google.com/travel/flights/ and compare prices for economy class round-trip flights from Dubai to Rome departing on March 1, 2024, and returning on March 8, 2024, then select the option with the fewest stops. |
| 21 | Google Flights--25 | Go to https://www.google.com/travel/flights/ and find a one-way business class flight from Buenos Aires to Amsterdam on March 10, 2024, then provide the details of the flight with the shortest duration. |
| 22 | Google Flights--26 | Go to https://www.google.com/travel/flights/ and search for the cheapest round-trip flights from Bangkok to Madrid leaving on February 26, 2024, and returning on February 28, 2024, then provide options under $1000. |
| 23 | Google Flights--27 | Go to https://www.google.com/travel/flights/ and locate a one-way flight from Johannesburg to Toronto on March 30, 2024, for one adult, then analyze the price trends for the following month. |
| 24 | Google Flights--28 | Go to https://www.google.com/travel/flights/ and find the best-priced round-trip flight from Seattle to Paris departing on February 27, 2024, and returning on March 1, 2024, with a maximum of one stop. |
| 25 | Google Flights--29 | Go to https://www.google.com/travel/flights/ and compare the prices and total travel time of non-stop flights from Mexico City to Frankfurt departing on March 5, 2024, and returning on March 15, 2024. |
| 26 | Google Flights--30 | Go to https://www.google.com/travel/flights/ and find the most affordable one-way flight from Cape Town to Singapore departing on March 20, 2024, then include the airline and total number of layovers. |
| 27 | Google Flights--31 | Go to https://www.google.com/travel/flights/ and find a one-way economy flight from Auckland to Honolulu on March 25, 2024, browse the full page, and display a flight option with the most stops. |
| 28 | Google Flights--33 | Go to https://www.google.com/travel/flights/ and find a one-way flight from Shanghai to Vancouver on February 27, 2024, then compare the options based on carbon dioxide emissions. |
| 29 | Google Flights--34 | Go to https://www.google.com/travel/flights/ and compare business class flight options from Lisbon to Singapore for a one-way trip on March 15, 2024, select one of the flights, then see which websites offer its booking options and which one is the cheapest. |
| 30 | Google Flights--35 | Go to https://www.google.com/travel/flights/ and find the lowest-priced one-way flight from Cairo to Montreal on February 21, 2024, then include the total travel time and number of stops. |
| 31 | Google Flights--37 | Go to https://www.google.com/travel/flights/ and locate a round-trip flight from Buenos Aires to Beijing leaving on February 28, 2024, and returning on March 3, 2024, then check out one of the options and tell if the airline for the return flight is the same as the departure flight. |
| 32 | Google Flights--38 | Go to https://www.google.com/travel/flights/ and compare the prices and flight durations for economy class flights from Oslo to Dubai departing on March 8, 2024, then show the options with no more than two layovers. |
| 33 | Google Flights--39 | Go to https://www.google.com/travel/flights/ and find a one-way flight from Prague to a city in Japan on March 20, 2024, then tell which city in Japan is cheaper to go to, Tokyo or a certain city in Hokkaido. |
| 34 | Google Flights--40 | Go to https://www.google.com/travel/flights/ and browse destinations on the homepage from Seattle, look at destinations on a map, then recommend some famous places to travel that are within a reasonable distance and price. |
| 35 | Google Flights--41 | Go to https://www.google.com/travel/flights/ and choose a one-way business class ticket from Hong Kong to Glacier National Park on March 8, 2024, offering a 1-stop ticket. |

#### Google Map

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Google Map--0 | Go to https://www.google.com/maps/ and find 5 beauty salons with ratings greater than 4.8 in Seattle, WA. |
| 2 | Google Map--1 | Go to https://www.google.com/maps/ and tell one bus stop that is nearest to the intersection of Main Street and Amherst Street in Altavista. |
| 3 | Google Map--2 | Go to https://www.google.com/maps/ and find Apple Stores close to zip code 90028. |
| 4 | Google Map--3 | Go to https://www.google.com/maps/ and find the route with the least amount of walking from Central Park Zoo to the Broadway Theater in New York. |
| 5 | Google Map--4 | Go to https://www.google.com/maps/ and plan a trip from Boston Logan Airport to North Station. |
| 6 | Google Map--5 | Go to https://www.google.com/maps/ and search for a parking garage near Thalia Hall in Chicago that isn't open 24 hours. |
| 7 | Google Map--6 | Go to https://www.google.com/maps/ and find all Uniqlo locations in Chicago, IL. |
| 8 | Google Map--7 | Go to https://www.google.com/maps/ and find bus stops in Alanson, MI. |
| 9 | Google Map--8 | Go to https://www.google.com/maps/ and find a place to climb within 2 miles of zip code 90028. |
| 10 | Google Map--9 | Go to https://www.google.com/maps/ and find the art gallery that is nearest to Los Angeles Hindu Temple. |
| 11 | Google Map--10 | Go to https://www.google.com/maps/ and search for a park in the state of California called Castle Mountains National Monument, then find out its Basic Information. |
| 12 | Google Map--11 | Go to https://www.google.com/maps/ and locate a large store in Washington that has kids' and maternity products, then check if it has a parking lot. |
| 13 | Google Map--12 | Go to https://www.google.com/maps/ and find 5 places that serve burgers near zip code 44012, then sort these 5 places by highest rating. |
| 14 | Google Map--13 | Go to https://www.google.com/maps/ and find a parking lot in Gloucester and book a ride from there to North Plymouth, then view the map to understand the route better. |
| 15 | Google Map--14 | Go to https://www.google.com/maps/ and find motorcycle parking near Radio City Music Hall. |
| 16 | Google Map--15 | Go to https://www.google.com/maps/ and find daytime-only parking nearest to Madison Square Garden, then summarize what people are saying about it. |
| 17 | Google Map--16 | Go to https://www.google.com/maps/ and find EV charging supported parking closest to the Smithsonian museum. |
| 18 | Google Map--17 | Go to https://www.google.com/maps/ and search for locksmiths open now but not open 24 hours in Texas City. |
| 19 | Google Map--18 | Go to https://www.google.com/maps/ and find a route between Chicago and Los Angeles, then print the route details. |
| 20 | Google Map--19 | Go to https://www.google.com/maps/ and provide the name of the Hilton hotel closest to Pittsburgh Airport, then tell the walking time to the nearest supermarket from the hotel. |
| 21 | Google Map--20 | Go to https://www.google.com/maps/ and find the Tesla Destination Charger closest to the National Air and Space Museum. |
| 22 | Google Map--21 | Go to https://www.google.com/maps/ and identify the nearest bus stop to the corner of Elm Street and Oak Street in Massachusetts. |
| 23 | Google Map--22 | Go to https://www.google.com/maps/ and find a Best Buy store near zip code 33139. |
| 24 | Google Map--23 | Go to https://www.google.com/maps/ and determine the shortest walking route from The Metropolitan Museum of Art to Times Square in New York. |
| 25 | Google Map--24 | Go to https://www.google.com/maps/ and plan a journey from San Francisco International Airport to Union Square via driving. |
| 26 | Google Map--25 | Go to https://www.google.com/maps/ and search for a parking facility near the Fox Theater in Detroit that closes at night. |
| 27 | Google Map--26 | Go to https://www.google.com/maps/ and search for Los Angeles, try to print the map as PDF, then summarize the information on the map. |
| 28 | Google Map--27 | Go to https://www.google.com/maps/ and locate the Target stores in Atlanta, GA, then tell how many results are shown on the map. |
| 29 | Google Map--28 | Go to https://www.google.com/maps/ and find the search settings, then tell what options are shown on that page. |
| 30 | Google Map--29 | Go to https://www.google.com/maps/ and identify bus stops in Ypsilanti, MI, then list three of them. |
| 31 | Google Map--30 | Go to https://www.google.com/maps/ and locate a parking lot near the Brooklyn Bridge that is open 24 hours, then review the user comments about it. |
| 32 | Google Map--31 | Go to https://www.google.com/maps/ and first search New York's Central Park Zoo, then find the way to share the map and tell what the generated sharing link is. |
| 33 | Google Map--33 | Go to https://www.google.com/maps/ and check out Denver International Airport's information, then tell which level has the least proportion in reviews, and what its Accessibility and Amenities are. |
| 34 | Google Map--34 | Go to https://www.google.com/maps/ and find a hiking trail within 2 miles of zip code 80202. |
| 35 | Google Map--35 | Go to https://www.google.com/maps/ and search for a natural reserve in Texas called Big Bend National Park, then gather its Basic Information. |
| 36 | Google Map--36 | Go to https://www.google.com/maps/ and identify 5 restaurants serving pizza near zip code 30309, then rank them by their ratings. |
| 37 | Google Map--37 | Go to https://www.google.com/maps/ and locate a parking area in Salem and find a route from there to Marblehead, including map directions for better understanding. |
| 38 | Google Map--38 | Go to https://www.google.com/maps/ and search for bicycle parking near the Empire State Building. |
| 39 | Google Map--39 | Go to https://www.google.com/maps/ and find a route from Miami to New Orleans, then provide the detailed route information. |
| 40 | Google Map--40 | Go to https://www.google.com/maps/ and find a restaurant in Boston that serves Boston lobster with a rating of 4.6 or higher, then check out what a one-star review says. |

#### Google Search

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Google Search--0 | Go to https://www.google.com/ and find the initial release date for the movie Guardians of the Galaxy Vol. 3. |
| 2 | Google Search--1 | Go to https://www.google.com/ and find Kevin Durant's bio. |
| 3 | Google Search--2 | Go to https://www.google.com/ and search for the latest news title about the NBA team the Los Angeles Lakers. |
| 4 | Google Search--3 | Go to https://www.google.com/ and show a list of comedy movies sorted by user ratings, then show the top 5 movies. |
| 5 | Google Search--4 | Go to https://www.google.com/ and show the most played games on Steam, then tell the number of players in-game at this time. |
| 6 | Google Search--5 | Go to https://www.google.com/ and find the score of the latest NBA game played by the Phoenix Suns. |
| 7 | Google Search--7 | Go to https://www.google.com/ and find the software requirements for iPhones that support AirDrop's ability to continue transmitting over the web when out of range. |
| 8 | Google Search--8 | Go to https://www.google.com/ and find the YouTube video 'Oscars 2023: Must-See Moments!', then tell who the first comment displayed under that video belongs to, and how many thumbs up and replies it has. |
| 9 | Google Search--9 | Go to https://www.google.com/ and show the rating of the movie Prometheus on IMDb and Rotten Tomatoes. |
| 10 | Google Search--10 | Go to https://www.google.com/ and find the No. 1 weekly charts ranked artist based on Billboard, then tell the 10 most played songs by this artist until now. |
| 11 | Google Search--12 | Go to https://www.google.com/ and find the year that Tom Brady had the most touchdowns in a single season. |
| 12 | Google Search--13 | Go to https://www.google.com/ and find Jerry Trainor's upcoming projects. |
| 13 | Google Search--15 | Go to https://www.google.com/ and try to log in to Twitter with email webagenttest@testmail.com and password test123456, then let me know if the login was successful. |
| 14 | Google Search--16 | Go to https://www.google.com/ and find how many members there are in the OpenAI community on Reddit, and what the hottest news right now is. |
| 15 | Google Search--17 | Go to https://www.google.com/ and tell the names of Trump's kids. |
| 16 | Google Search--18 | Go to https://www.google.com/ and find when and where the most recent World Cup was held, and which team was the winner. |
| 17 | Google Search--19 | Go to https://www.google.com/ and find the first 7 bits of the SHA of BERT's latest commit on GitHub, and what exactly was changed in that commit. |
| 18 | Google Search--20 | Go to https://www.google.com/ and find the release date for the latest "Fast & Furious" movie. |
| 19 | Google Search--21 | Go to https://www.google.com/ and show a list of the top 5 highest-grossing animated movies, sorted by box office earnings. |
| 20 | Google Search--22 | Go to https://www.google.com/ and browse and list the top three trending topics this month in New York City. |
| 21 | Google Search--24 | Go to https://www.google.com/ and find the name of the star system closest to the Solar System, and the discovered planets in it. |
| 22 | Google Search--25 | Go to https://www.google.com/ and get the latest news headline about the English Premier League football club Manchester United. |
| 23 | Google Search--26 | Go to https://www.google.com/ and identify the hardware requirements for using the latest version of Adobe Photoshop on a Mac. |
| 24 | Google Search--27 | Go to https://www.google.com/ and check the current air quality index in Paris. |
| 25 | Google Search--28 | Go to https://www.google.com/ and check the IMDb and Metacritic scores of the movie "Inception". |
| 26 | Google Search--29 | Go to https://www.google.com/ and find out the current world record for the men's 100m sprint. |
| 27 | Google Search--30 | Go to https://www.google.com/ and find the current number one artist on the Spotify Global Top 50 chart, then list his/her top 10 songs as of now. |
| 28 | Google Search--31 | Go to https://www.google.com/ and discover which year Cristiano Ronaldo scored the most goals in a single season. |
| 29 | Google Search--32 | Go to https://www.google.com/ and find out where and when the most recent UEFA Champions League final was held, and which team won. |
| 30 | Google Search--33 | Go to https://www.google.com/ and find and copy the SHA of the latest commit in the TensorFlow repository on GitHub, then find a textbox to paste and tell what the SHA is. |
| 31 | Google Search--34 | Go to https://www.google.com/ and determine the distance from Earth to Mars as of today's date. |
| 32 | Google Search--35 | Go to https://www.google.com/ and look up the latest research paper related to black holes published in the journal "Nature Astronomy". |
| 33 | Google Search--36 | Go to https://www.google.com/ and search for the most recent Nobel Prize winner in Physics and their contribution to the field. |
| 34 | Google Search--37 | Go to https://www.google.com/ and find the current top 3 super-earth planets, then give a brief introduction to them. |
| 35 | Google Search--38 | Go to https://www.google.com/ and search for the next visible solar eclipse in North America and its expected date, and tell about the one after that. |
| 36 | Google Search--39 | Go to https://www.google.com/ and identify the top-10 trending travel destinations for 2024 through a blog, then tell how many of them are in Asia. |
| 37 | Google Search--40 | Go to https://www.google.com/ and look up the elevation of Mount Kilimanjaro. |
| 38 | Google Search--41 | Go to https://www.google.com/ and look up the current statistics of the air pollution level in Los Angeles. |
| 39 | Google Search--42 | Go to https://www.google.com/ and find an article that explains the major differences between American English and British English. |

#### Huggingface

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Huggingface--0 | Go to https://huggingface.co/ and find a pre-trained NLP model that can perform sentiment analysis, ensuring the model's last update is within March 2023. |
| 2 | Huggingface--2 | Go to https://huggingface.co/ and discover three new and popular open-source NLP models for language translation released in the past month. |
| 3 | Huggingface--3 | Go to https://huggingface.co/ and look up a model with a license of cc-by-sa-4.0 with the most likes. |
| 4 | Huggingface--4 | Go to https://huggingface.co/ and locate an open-source conversational AI model trained in English, then list its main features and applications. |
| 5 | Huggingface--5 | Go to https://huggingface.co/ and find a model for recipe generation, then retrieve the information of the model, including its name, model size, and tensor type. |
| 6 | Huggingface--7 | Go to https://huggingface.co/ and tell which is the most downloaded audio-related dataset currently. |
| 7 | Huggingface--8 | Go to https://huggingface.co/ and retrieve an example of a pre-trained language model in NLP, then identify the tasks it is specifically designed for, like translation or text summarization. |
| 8 | Huggingface--9 | Go to https://huggingface.co/ and find the most downloaded machine translation model focusing on English and Japanese (en-ja), then report the evaluation metrics stated for it. |
| 9 | Huggingface--11 | Go to https://huggingface.co/ and identify the latest updated image-to-video model, then summarize its main features. |
| 10 | Huggingface--12 | Go to https://huggingface.co/ and find the most recently updated machine learning model that focuses on Error Correction. |
| 11 | Huggingface--13 | Go to https://huggingface.co/ and search for LLaMA in the docs, then tell what type the spaces_between_special_tokens parameter in LlamaTokenizer is and what its default value is. |
| 12 | Huggingface--14 | Go to https://huggingface.co/ and find how much the Pro account is for a month and what the features are. |
| 13 | Huggingface--15 | Go to https://huggingface.co/ and identify the most downloaded models that use the PaddlePaddle library. |
| 14 | Huggingface--16 | Go to https://huggingface.co/ and find information on the latest pre-trained language model suitable for text classification, then briefly describe its intended use case and architecture. |
| 15 | Huggingface--17 | Go to https://huggingface.co/ and find the most recently updated open-source project related to NLP, then provide the project's name, creator, and a brief description of its functionality. |
| 16 | Huggingface--18 | Go to https://huggingface.co/ and look up TRL's forward modelling in the documentation on how to add a margin to a loss. |
| 17 | Huggingface--19 | Go to https://huggingface.co/ and explore and summarize the features of the most recent open-source NLP model released for English text summarization. |
| 18 | Huggingface--20 | Go to https://huggingface.co/ and locate a pre-trained NLP model that specializes in named entity recognition (NER), then confirm that the model was last updated in 2022 and has 1M+ downloads. |
| 19 | Huggingface--21 | Go to https://huggingface.co/ and look up the tour about how to use the 'pipeline' feature in the Transformers library for sentiment analysis, then identify the default model it uses. |
| 20 | Huggingface--22 | Go to https://huggingface.co/ and identify the steps to convert a PyTorch model to TensorFlow using the Transformers library as described in the documentation. |
| 21 | Huggingface--23 | Go to https://huggingface.co/ and identify three innovative and widely recognized open-source NLP models for automatic speech recognition released in the past month. |
| 22 | Huggingface--24 | Go to https://huggingface.co/ and search for a model with an Apache-2.0 license that has received the highest number of likes. |
| 23 | Huggingface--25 | Go to https://huggingface.co/ and in the documentation, find the tutorial on loading adapters with PEFT, then tell how to load in 8bit or 4bit. |
| 24 | Huggingface--26 | Go to https://huggingface.co/ and identify a model designed for generating travel chats, then obtain information about the model, including its name, size, and training framework. |
| 25 | Huggingface--27 | Go to https://huggingface.co/ and determine the most downloaded dataset related to Text Retrieval in NLP. |
| 26 | Huggingface--28 | Go to https://huggingface.co/ and retrieve an example of a pre-trained model optimized for question answering tasks, then detail the languages it supports. |
| 27 | Huggingface--29 | Go to https://huggingface.co/ and summarize the description of the recent open-source NLP model released for medical summarization. |
| 28 | Huggingface--30 | Go to https://huggingface.co/ and identify the most downloaded English-Chinese (en-zh) machine translation model, then report its latest performance metrics and usage guidelines. |
| 29 | Huggingface--31 | Go to https://huggingface.co/ and identify the latest machine learning model that specializes in detecting fake news, including the date of its last update. |
| 30 | Huggingface--32 | Go to https://huggingface.co/ and search for the model 'GPT-J-6B', then find the 'temperature' parameter in its settings and tell its default value. |
| 31 | Huggingface--33 | Go to https://huggingface.co/ and list three docs, then tell how many GitHub stars they have earned so far. |
| 32 | Huggingface--34 | Go to https://huggingface.co/ and list the benefits of the Hugging Face classroom mentioned on the website. |
| 33 | Huggingface--35 | Go to https://huggingface.co/ and find the latest Diffusion-related blog, then read its intro or overview section to roughly summarize the content of the blog. |
| 34 | Huggingface--36 | Go to https://huggingface.co/ and summarize all the payment plans and their advantages in the pricing. |
| 35 | Huggingface--37 | Go to https://huggingface.co/ and browse the daily paper, then tell the title of the first article, how many upvotes it has received, and whether there is any related model or data release. |
| 36 | Huggingface--38 | Go to https://huggingface.co/ and investigate the 'transformers' library in the documentation, focusing on how to add new tokens to a tokenizer. |
| 37 | Huggingface--39 | Go to https://huggingface.co/ and investigate in the documentation how to utilize the 'Trainer' API for training a model on a custom dataset, then note the configurable parameters of the Trainer class. |
| 38 | Huggingface--40 | Go to https://huggingface.co/ and check out Text Embeddings Inference in the docs to summarise the strengths of the toolkit. |
| 39 | Huggingface--41 | Go to https://huggingface.co/ and find the current Text-to-3D model with the highest number of downloads, then tell whether there are Spaces that use the model. |
| 40 | Huggingface--42 | Go to https://huggingface.co/ and check the Dataset Viewer for ai2lumos/lumos_complex_qa_plan_onetime, then tell what the content corresponding to user in the first message is. |

#### Wolfram Alpha

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Wolfram Alpha--0 | Go to https://www.wolframalpha.com/ and calculate the derivative of x^2 when x=5.6. |
| 2 | Wolfram Alpha--1 | Go to https://www.wolframalpha.com/ and give a constraint on the set of inequalities for the inner region of the pentagram. |
| 3 | Wolfram Alpha--2 | Go to https://www.wolframalpha.com/ and calculate 3^71, retaining 5 significant figures in scientific notation. |
| 4 | Wolfram Alpha--3 | Go to https://www.wolframalpha.com/ and let g(x) be the integral of x^2 cos(2x), then write the expression of g(x). |
| 5 | Wolfram Alpha--4 | Go to https://www.wolframalpha.com/ and pack 24 circles in a circle radius r, compare Densest known packing and Square packing, then tell the radius of the inner circles. |
| 6 | Wolfram Alpha--5 | Go to https://www.wolframalpha.com/ and show the solution of y"(z) + sin(y(z)) = 0. |
| 7 | Wolfram Alpha--6 | Go to https://www.wolframalpha.com/ and simplify x^5-20x^4+163x^3-676x^2+1424x-1209 to have fewer items. |
| 8 | Wolfram Alpha--7 | Go to https://www.wolframalpha.com/ and give the final angle and final length after 6s of a Spring pendulum with spring equilibrium length=0.12m, initial length=0.24m, initial angle=80deg, mass=1kg, spring constant=120 N/m. |
| 9 | Wolfram Alpha--8 | Go to https://www.wolframalpha.com/ and convert 12 lbs of 4-cyanoindole to molar and indicate the percentage of C, H, N. |
| 10 | Wolfram Alpha--9 | Go to https://www.wolframalpha.com/ and find the annual energy production of Diablo Canyon 2 in 2010. |
| 11 | Wolfram Alpha--10 | Go to https://www.wolframalpha.com/ and give the geomagnetic field on June 20, 2023 in Oslo. |
| 12 | Wolfram Alpha--11 | Go to https://www.wolframalpha.com/ and show the electrical resistivity of UNS A92024 and UNS G10800 at 20 degrees Celsius. |
| 13 | Wolfram Alpha--12 | Go to https://www.wolframalpha.com/ and find which character in unicode 8900 to 8920 looks like a snowflake. |
| 14 | Wolfram Alpha--13 | Go to https://www.wolframalpha.com/ and find what 10,000 US dollars is worth now in 1980 and in 1970. |
| 15 | Wolfram Alpha--14 | Go to https://www.wolframalpha.com/ and compare the total Calories of whopper vs baconator vs big mac, assuming each serving of food is 300g. |
| 16 | Wolfram Alpha--15 | Go to https://www.wolframalpha.com/ and show the blood relationship fraction between you and your father's mother's sister's son. |
| 17 | Wolfram Alpha--16 | Go to https://www.wolframalpha.com/ and calculate how long it will take for a male with current weight 90 kg, 40 year old, 175 cm to lose 17 kg if he intakes 1500 calories every day. |
| 18 | Wolfram Alpha--17 | Go to https://www.wolframalpha.com/ and show the average price of movie ticket in Providence, Nashville, Boise in 2023. |
| 19 | Wolfram Alpha--18 | Go to https://www.wolframalpha.com/ and plot Albert Einstein curve with Parametric equations. |
| 20 | Wolfram Alpha--19 | Go to https://www.wolframalpha.com/ and find the approximate time to sunburn for each skin type when standing in the sun from 11:00 am with SPF 5 in Australia. |
| 21 | Wolfram Alpha--20 | Go to https://www.wolframalpha.com/ and compute the integral of 3e^(2x) from x=0 to x=5. |
| 22 | Wolfram Alpha--21 | Go to https://www.wolframalpha.com/ and calculate (1+0.1*i)^8 + (1-0.2*i)^8 where i is a complex number. |
| 23 | Wolfram Alpha--22 | Go to https://www.wolframalpha.com/ and determine the area of a regular hexagon with a side length of 7 cm. |
| 24 | Wolfram Alpha--23 | Go to https://www.wolframalpha.com/ and calculate the population growth rate of Canada from 2020 to 2023. |
| 25 | Wolfram Alpha--24 | Go to https://www.wolframalpha.com/ and solve the differential equation y''(t) - 2y'(t) + 10y(t) = 0 and display its general solution. |
| 26 | Wolfram Alpha--25 | Go to https://www.wolframalpha.com/ and calculate the final position and velocity of a projectile launched at 45 degrees with an initial speed of 30 m/s after 3 seconds. |
| 27 | Wolfram Alpha--26 | Go to https://www.wolframalpha.com/ and convert 15 kilograms of sulfuric acid to moles and display the percentage composition of H, S, and O by weight. |
| 28 | Wolfram Alpha--27 | Go to https://www.wolframalpha.com/ and display the thermal conductivity of Copper (Cu) and Aluminum (Al) at 25 degrees Celsius. |
| 29 | Wolfram Alpha--28 | Go to https://www.wolframalpha.com/ and identify the character in Unicode range 9632 to 9650 that represents a hollow parallelogram. |
| 30 | Wolfram Alpha--29 | Go to https://www.wolframalpha.com/ and create a plot of cat curve. |
| 31 | Wolfram Alpha--30 | Go to https://www.wolframalpha.com/ and calculate the estimated time to sunburn for different skin types when exposed to the sun at 1:00 pm with SPF 1 in Brazil. |
| 32 | Wolfram Alpha--31 | Go to https://www.wolframalpha.com/ and determine the current temperature and wind speed in Chicago, IL. |
| 33 | Wolfram Alpha--32 | Go to https://www.wolframalpha.com/ and print all prime numbers between 1000 and 1200. |
| 34 | Wolfram Alpha--33 | Go to https://www.wolframalpha.com/ and identify the electrical energy output of a hydroelectric power plant named Itaipu Dam in 2023. |
| 35 | Wolfram Alpha--34 | Go to https://www.wolframalpha.com/ and calculate the mass of Jupiter compared to Earth and find the length of one day on Jupiter. |
| 36 | Wolfram Alpha--35 | Go to https://www.wolframalpha.com/ and calculate the determinant of a 6x6 Hilbert matrix. |
| 37 | Wolfram Alpha--36 | Go to https://www.wolframalpha.com/ and determine the convergence or divergence of the series Σ (n=1 to ∞) of 1/(n^3 + 1). |
| 38 | Wolfram Alpha--37 | Go to https://www.wolframalpha.com/ and find how many days are there between February 12, 2024 and August 9, 2050. |
| 39 | Wolfram Alpha--38 | Go to https://www.wolframalpha.com/ and compute the length of a curve defined by y = 2x^3 - 3x^2 + 4x - 5 from x = 0 to x = 3. |
| 40 | Wolfram Alpha--39 | Go to https://www.wolframalpha.com/ and use Wolfram alpha to write the expression of the ellipse x^2 + 3 y^2 = 4 rotated 33 degrees counterclockwise. |
| 41 | Wolfram Alpha--40 | Go to https://www.wolframalpha.com/ and calculate the approximate amount of fat burned by a 28yo, 172cm tall, 70kg woman running for 30min at a pace of 6min/mile. |
| 42 | Wolfram Alpha--41 | Go to https://www.wolframalpha.com/ and find the approximate Heart Rate Reserve of a 50 year old man who has a heart rate of 60bpm at rest. |
| 43 | Wolfram Alpha--42 | Go to https://www.wolframalpha.com/ and find the raw memory of a 100.2" * 123.5" true colour picture at 72 ppi. |
| 44 | Wolfram Alpha--43 | Go to https://www.wolframalpha.com/ and find how many combinations there are for a polyominoes of order 6 (2-sided), and how many of them have only 2 rows in total. |
| 45 | Wolfram Alpha--44 | Go to https://www.wolframalpha.com/ and solve the ODE, g' + cos(g) = 0, and determine the value of the constant by the condition that g(0) = 1 if there is a constant in the result. |
| 46 | Wolfram Alpha--45 | Go to https://www.wolframalpha.com/ and summarise the Metabolic properties of a 175cm tall, 85kg, 40yo man climbing 2500 steps at about 18cm per step and 40 steps per minute. |

### Failed Cases

#### Allrecipes

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Allrecipes--16 | Go to https://www.allrecipes.com/ and find a five-star chocolate chip cookie recipe that takes less than 1 hour to make, then note the number of reviews and the main ingredients required. |

#### Amazon

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Amazon--7 | Go to https://www.amazon.com/ and browse women's hiking boots, then filter the results to show only those that are waterproof, have a rating of at least 4 stars, and are size 6. |

#### ArXiv

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | ArXiv--34 | Go to https://arxiv.org/ and search for the most recent paper related to non-commutative geometry submitted by an author with the first name John, then provide the title and the abstract. |

#### Cambridge Dictionary

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Cambridge Dictionary--41 | Go to https://dictionary.cambridge.org/ and find and browse the Shop section, listing 3 items. |
| 2 | Cambridge Dictionary--42 | Go to https://dictionary.cambridge.org/ and convert the homepage from English (UK) to Deutsch. |

#### Coursera

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Coursera--17 | Go to https://www.coursera.org/ and find how many results there are for a search on Machine Learning, then filtered by Credit Eligible and 1-4 Years duration. |
| 2 | Coursera--28 | Go to https://www.coursera.org/ and locate a Guided project related to 'Astrophysics' suitable for advanced learners, then mention the course duration, the institution offering it, and the main subjects covered in the course. |

#### Google Flights

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Google Flights--10 | Go to https://www.google.com/travel/flights/ and locate the cheapest round-trip flights from New York to Tokyo leaving on January 25, 2024, and returning on February 15, 2024. |
| 2 | Google Flights--13 | Go to https://www.google.com/travel/flights/ and find the cheapest round-trip flight option from New York City to Tokyo for a departure on January 10, 2024, and a return on January 24, 2024. |
| 3 | Google Flights--17 | Go to https://www.google.com/travel/flights/ and find the cheapest round-trip flight from New York to Paris leaving on December 27, 2023, and returning on January 10, 2024. |
| 4 | Google Flights--18 | Go to https://www.google.com/travel/flights/ and compare flight options from New York to Tokyo for a round trip leaving on January 25, 2024, and returning on February 15, 2024, for one adult, prioritizing the comparisons by the shortest travel time. |
| 5 | Google Flights--20 | Go to https://www.google.com/travel/flights/ and book a round-trip flight from San Francisco to Berlin departing on March 5, 2024, and returning on March 12, 2024, then find the option with the shortest total travel time. |
| 6 | Google Flights--32 | Go to https://www.google.com/travel/flights/ and search for round-trip flights from Stockholm to Toronto departing on March 3, 2024, and returning on March 10, 2024, then sort the results to find the shortest total travel time. |

#### Google Map

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Google Map--32 | Go to https://www.google.com/maps/ and search for plumbers available now but not open 24 hours in Orlando, FL. |

#### Google Search

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Google Search--6 | Go to https://www.google.com/ and browse the monthly trending searches in Columbus. |
| 2 | Google Search--11 | Go to https://www.google.com/ and according to FlightAware, tell the busiest airport last week and its total arrivals and departures last week. |
| 3 | Google Search--23 | Go to https://www.google.com/ and retrieve a short biography of LeBron James. |

### Unreachable Cases

#### Allrecipes

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Allrecipes--19 | Go to https://www.allrecipes.com/ and find a vegan lasagna recipe that requires 10 ingredients or fewer and has more than 200 reviews, then provide a brief overview of the ingredient list and the total prep and cook time. |

#### Amazon

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Amazon--6 | Go to https://www.amazon.com/ and browse black strollers priced between $100 and $200, then find one among these with over 20,000 reviews and a rating greater than 4 stars. |

#### Apple

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Apple--4 | Go to https://www.apple.com/ and find how much it costs to buy a MacBook Pro 16-inch with the Apple M3 Max chip, 16-core CPU, 40-core GPU, 64GB unified memory, and 1TB SSD. |
| 2 | Apple--9 | Go to https://www.apple.com/ and check the Apple Store for the availability of the latest iPhone model, then schedule an in-store pickup at the nearest Apple Store for January 10, 2024. |
| 3 | Apple--41 | Go to https://www.apple.com/ and find how much it costs to buy an iPad mini with 64GB storage and Wi-Fi + Cellular connectivity (no engraving, no Apple Pencil, no Smart Folio, no Apple Trade In). |

#### ArXiv

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | ArXiv--41 | Go to https://arxiv.org/ and find the button to share the arXiv non-profit store, follow the QR code to share the shop, then add the arXiv Forever short sleeve (XL) to the cart. |

#### BBC News

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | BBC News--18 | Go to https://www.bbc.com/news/ and visit BBC News Audio, then tell what the best podcasts for 2023 are and list 2 of them. |
| 2 | BBC News--29 | Go to https://www.bbc.com/news/ and visit BBC News Audio, then find out which podcast episode is currently featured as the "New Releases". |

#### Cambridge Dictionary

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Cambridge Dictionary--39 | Go to https://dictionary.cambridge.org/ and try the Word Scramble game in the Plus section, and try to beat the clock by unscrambling the letters to spell the word (just try the first example). |

#### ESPN

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | ESPN--35 | Go to https://www.espn.com/ and browse to find when the next game of the Los Angeles Lakers will start, then navigate to the ticket purchasing website and tell what the cheapest ticket available is. |

#### Google Flights

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Google Flights--36 | Go to https://www.google.com/travel/flights/ and search for round-trip flights from Helsinki to New Delhi departing on March 28, 2024, and returning on April 4, 2024, then filter the results to show only flights under $1000. |

#### Google Search

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Google Search--14 | Go to https://www.google.com/ and find the retired player from the year before last named James Smith, then tell which club he was a member of from 2020-2021. |

#### Huggingface

| # | Task ID | Task Description |
| :---: | :--- | :--- |
| 1 | Huggingface--1 | Go to https://huggingface.co/ and use the Inference API to generate a short story about a dragon and a wizard. |
| 2 | Huggingface--6 | Go to https://huggingface.co/ and find the model sentence-transformers/all-MiniLM-L6-v2, then use the Inference API on the webpage to get the similarity of the two sentences: 'Tomorrow is Sunday' and 'Eat a burger on Sunday'. |
| 3 | Huggingface--10 | Go to https://huggingface.co/ and open the space argilla/notux-chat-ui, then interact with it by asking 'which team trained you' and tell its answer. |

</details>