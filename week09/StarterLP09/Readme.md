# Learning Practice: Enhancing Testing with Large Language Models

## The Product

You will use an LLM to help design tests for North Vacation Booking.

The application has the following requirements:

- A reservation must be between 1 and 31 nights.
- A reservation must include between 1 and 12 guests.
- The price is $200 per night.
- Each valid reservation includes a one-time $50 cleaning fee.
- Each guest over five costs an additional $25 per night.
- The check-in date must occur before the checkout date.
- The checkout date is not counted as a reserved night.
- All requested nights must be available.
- Invalid booking information produces an error.
- Unavailable dates produce an unavailable error.

You are responsible for reviewing and verifying everything produced by the LLM.

## Step 1: Create Your Own Test Ideas

Before using an LLM, create at least **five test ideas** from the requirements.

Include:

- The requirement being tested
- The input or action
- The expected result

<details>
<summary>Test idea table</summary>

| Requirement | Input or Action | Expected Result |
| ----------- | --------------- | --------------- |
| Every valid reservation is is 1-31 nights long | Enter dates 1-15 | Reservation flow continues (it's possible to reserve it)  |
| Every additional guest past 5 costs $25 ea. | System automatically applies 25$ for 2 people for an input of 7 guests | Charges are 200$ a night + cleaning fee($50) + $50 for 2 extra guests |
| Checkout date is not a reserved date | Attempt to book 1 night, with checkin/checkout same day | System provides an Error |

</details>

## Step 2: Use a General Prompt

Give an LLM the following prompt:

```text
Create tests for a vacation booking application.
```

Save the complete response:
>I don't have your codebase, so I'll write a pytest suite against a small reference implementation (booking, pricing, >availability, cancellation and refunds) that you can swap for your real service.

>I wrote a pytest suite, test_booking.py, with a small reference implementation in booking.py so it has something to run against. I couldn't install pytest here (the sandbox has no network), so I haven't run the suite. I did check by hand that the pricing and refund numbers it expects match what booking.py returns.

>What the tests cover

>Pricing: nightly rate, cleaning fee, 10% tax, and a 10% discount from 7 nights. It tests 6 vs. 7 nights to catch off-by-one errors.
>Validation: blank names, check-out on or before check-in, past dates (same-day check-in is allowed), guest counts of 0, negative, over the maximum and exactly at the maximum, and unknown properties.
>Availability:
>Overlapping, contained and enclosing date ranges are rejected.
>Same-day turnover is allowed.
>Bookings on different properties don't conflict.
>A cancelled booking frees its dates.
>A failed booking doesn't block dates.
>Cancellation and refunds: a full refund 7 or more days out, 50% from 2 to 6 days, none inside 2 days, plus >double-cancel and unknown-booking errors.

>Adapting it to your app

>Replace booking.py with your real code, or change the imports and method names in the tests to match yours.
Update the pricing and refund numbers to match your business rules (tax rate, discount threshold, refund tiers).
Run pip install pytest and then pytest -v.

>If you tell me your stack (for example Django, Express/Jest or a React front end), I can write tests in that framework instead. I can also add API endpoint tests, payment mocking, concurrency tests for simultaneous bookings, or end-to-end tests with Playwright.

Review the response and identify:

- Test ideas that are useful
- Test ideas that are too vague
- Ideas that are not supported by the requirements
- Important requirements the response missed
- Expected results that are unclear or incomplete

<details>
<summary>Response evaluation table</summary>

| AI-Generated Idea | Useful, Vague, Unsupported, or Incorrect | Explanation |
| ----------------- | ---------------------------------------- | ----------- |
| A cancelled booking frees its dates. | Useful | This seems reasonable (Error guessing) |
| A failed booking doesn't block dates. | Useful | This seems reasonable (Error guessing) |
| Overlapping, contained and enclosing date ranges are rejected. | Vague | too much wrapped up into one point|
| Pricing: nightly rate, cleaning fee, 10% tax, and a 10% discount from 7 nights. | Incorrect | Doesn't match requirements (which it doesn't have anyway) |
| Validation: blank names, check-out on or before check-in, past dates (same-day check-in is allowed), guest counts of 0, negative, over the maximum and exactly at the maximum, and unknown properties. | Incorrect | Same-day check-in is *not* allowed |
| Cancellation and refunds: a full refund 7 or more days out, 50% from 2 to 6 days, none inside 2 days, plus double-cancel and unknown-booking errors. | Unsupported | Not in requirements |
| Bookings on different properties don't conflict. | Unsupported | Not in requirements (not enough info) |
</details>

## Step 3: Create a Contextual Prompt

Write a new prompt that gives the LLM enough information to produce more useful test ideas.

Save your prompt and the complete response:
<details>
<summary>My Prompt #1</summary>

Thanks for the extra work, but it's not quite what I need. Can you act as the Testing Manager for my team, and give me *10 testing ideas* based on these criteria: 
REQUIREMENTS:
%A reservation must be between 1 and 31 nights.%
% A reservation must include between 1 and 12 guests.%
% The price is $200 per night.%
%Each valid reservation includes a one-time $50 cleaning fee.%
% Each guest over five costs an additional $25 per night.%
%The check-in date must occur before the checkout date.%
%The checkout date is not counted as a reserved night.%
%All requested nights must be available.%
% Invalid booking information produces an error.%
% Unavailable dates produce an unavailable error.%

Our project is using React, so if we could switch to JavaScript related frameworks that would be better for the team. 
I would like tests to include data from requirements (fees, stay length, guest cap, etc.).
I would like to do branch testing, in particular, thanks.

</details>



<details>
<summary>Claude Response #1</summary>

RESPONSE:
Testing plan: 10 ideas (Jest, React Testing Library, Playwright)

Assumptions to confirm with the team

"Each guest over five" means guests 6 through 12 each add $25 per night.
Total = (nights × $200) + $50 + (max(0, guests − 5) × $25 × nights).
The requirements don't say which error wins when a request is both invalid and unavailable. I've proposed "invalid wins" in idea 7. Please confirm.
The branch map

Branch testing needs every decision point to be taken both ways at least once. These are the decisions I see in the requirements:

ID	Decision	True	False
B1	check-in < check-out	continue	INVALID error
B2	nights ≤ 31	continue	INVALID error
B3	guests ≥ 1	continue	INVALID error
B4	guests ≤ 12	continue	INVALID error
B5	guests > 5	add surcharge	no surcharge
B6	every night available	confirm booking	UNAVAILABLE error
B7	dates and guests are present and numeric	continue	INVALID error
The 10 ideas

1. Branch-coverage unit tests for the validation and pricing functions (Jest)
Write one test per outcome in the map above. Enforce it in CI with coverageThreshold: { global: { branches: 100 } } and jest --coverage. This is the backbone of your branch-testing goal.

2. Stay-length boundary table (test.each)

Nights	Expected
0 (same-day)	INVALID
1	valid, $250 with 1 guest
2	valid
30	valid
31	valid, $6,250 with 1 guest
32	INVALID

3. Guest-count boundary table
Test 0, 1, 5, 6, 12 and 13 guests. Also test non-integers (2.5), negatives, NaN, null and numeric strings. These exercise B3, B4 and B7.

4. Pricing table built from the fee rules

Nights	Guests	Calculation	Total
1	1	200 + 50	$250
3	5	600 + 50	$650
3	6	600 + 50 + 75	$725
1	12	200 + 50 + 175	$425
31	12	6,200 + 50 + 5,425	$11,675

The 5 → 6 guest jump is the most important row, because it tests B5 on both sides.

js
test.each([
  [1, 1, 250], [3, 5, 650], [3, 6, 725], [1, 12, 425], [31, 12, 11675],
])('%i nights, %i guests -> $%i', (nights, guests, total) => {
  expect(calculatePrice({ nights, guests })).toBe(total);
});

5. "Checkout date is not counted" and date edge cases

Jan 10 to Jan 13 is exactly 3 nights.
Check that the generated night list excludes the checkout date.
Test ranges that cross a month end, a year end, Feb 29 in a leap year, and a daylight-saving change. Use fake timers or fixed dates to avoid timezone flakiness.
Test check-out before check-in and check-in equal to check-out.

6. Availability: "all requested nights must be available"
Block a single night and request a range that includes it. Block the first, a middle and the last requested night, one at a time, and each should return UNAVAILABLE. Two cases confirm the checkout rule:

If the checkout date is blocked, the booking still succeeds.
If an existing booking ends on your check-in date (same-day turnover), the booking still succeeds.

7. Error type and precedence tests

An invalid request returns an INVALID error, and an unavailable request returns a distinct UNAVAILABLE error. Assert on the error code, not just that something threw.
Send a request that is both invalid and unavailable, for example 40 nights over blocked dates. Lock in the agreed precedence (proposed: INVALID).
Confirm that a rejected request doesn't reserve any dates, and that a failed attempt doesn't change availability.

8. React component tests (React Testing Library and user-event, with MSW)

Entering dates and guests updates the displayed price, including the cleaning fee and the surcharge once the guest count reaches 6.
Invalid input shows the right inline error: 32 nights, 13 guests, and check-out on or before check-in.
When MSW mocks the API to return UNAVAILABLE, the UI shows the unavailable message and keeps the user's inputs.
Query by role and label, for example getByRole('button', { name: /book/i }), so the tests also check accessibility.

9. Property-based tests (fast-check)
Generate random valid inputs and assert invariants instead of fixed examples:

The price is always at least $250.
With the same nights, the price never decreases as guests increase, and it jumps at guest 6.
With 5 or fewer guests, the price is exactly 200 * nights + 50.
Any input outside 1–31 nights or 1–12 guests is always rejected.

10. End-to-end tests (Playwright)
Run three flows in a real browser against a test backend:

Happy path: search, enter details, see the price, confirm, and see the confirmation.
Unavailable path: book the same dates twice, and the second attempt shows the unavailable error.
Boundary path: the 31-night, 12-guest booking shows $11,675 end to end.

Keep this layer small, since the lower layers cover the branches faster and more cheaply.

Suggested order of work

Start with ideas 1–4 (pure functions, fast, and they deliver the branch coverage). Add 5–7 for the date and error rules, then 8, 9 and 10 for UI, invariants and E2E.

I can turn ideas 1–4 into a runnable Jest file with validateReservation and calculatePrice stubs, or draft the React Testing Library tests for idea 8. Which would help your team more?
</details>


## Step 4: Evaluate the Contextual Response

Review the response generated from your contextual prompt.

For each test idea, decide whether to:

- Accept it
- Revise it
- Reject it

Explain your decision.

Check whether:

- The inputs follow the requirements.
- The expected results are specific.
- Pricing calculations are correct.
- Boundary values are correct.
- The test can actually be performed.
- The LLM introduced unsupported assumptions.
- Any requirements are still missing from the tests.

<details>
<summary>AI response review table</summary>

| AI-Generated Idea | Accept, Revise, or Reject | Reason | Required Correction |
| ----------------- | ------------------------- | ------ | ------------------- |
| 1. Branch coverage B1-B7 | Accept | It's great | No (however assess whether 100% branch coverage is unreasonable) |
| 2. Stay-length boundary table | Accept | Correct input assessment | None |
| 3. Guest-count boundary table | Accept | Correct input assessment | None (I like catching the decimals here) |
| 4. Pricing table built from the fee rules | Accept | Correct input assessment | None (I like testing B5 on both sides) |
| 5. "Checkout date is not counted" and date edge cases | Accept | Correct input assessment | None (Nice Error Guessing) |
| 6. Availability: "all requested nights must be available" | Revise | Confusing test | Full rewrite, it's written wreird |
| 7. Error type and precedence tests | Accept | I feel called out ("Assert on the error code, not just that something threw.") | None |
| 8. React component tests (React Testing Library and user-event, with MSW) | Revise | Requirements are too vague for this level of specificity | Follow-up with stakeholders and product owner |
| 9. Property-based tests (fast-check) | Reject | I don't like it | We are dropping this one |
| 10. End-to-end tests (Playwright) | Revise | Overkill | This feels like it overlaps with other tests, I want it trimmed down |

</details>


## Step 5: Compare the Prompts

Compare the results of the general prompt and your contextual prompt.

Include:

- Which prompt produced more useful test ideas
- How adding requirements changed the response
- One weakness found in the general response
- One weakness that remained in the contextual response
- One test idea the LLM suggested that you had not considered
- One test idea you created that the LLM missed

It goes without saying that a prompt with all the details is better. I am struggling to see how this is not just common sense. My first output from Claude was in Python, because Claude chose to guess I wanted tests in Python. That guess was probably "correct" with little/no information, since Python is likely the most prompted language. Adding requirements felt like the real assignment, I would have done it at the beginning. I think the ideas Claude gave were fine, however I would say a "weakness" is its desire to over-compensate. It usually tries to go large-scope as a default. Please see my note for #7:  `| 7. Error type and precedence tests | Accept | I feel called out ("Assert on the error code, not just that something threw.") | None |`. Claude called all the ideas I created.


## Step 6: Create the Final Test Cases

Using your own ideas and any useful AI suggestions, create at least **five final test cases**.

Every test case must be reviewed and corrected by you.

Include:

- Test case ID
- Requirement being tested
- Preconditions
- Inputs or actions
- Expected result
- Source of the idea

For the source, use one of the following:

- Human-generated
- AI-generated and verified
- AI-generated and revised

<details>
<summary>Final test case table</summary>

| Test Case ID | Requirement | Preconditions | Inputs or Actions | Expected Result | Source |
| ------------ | ----------- | ------------- | ----------------- | --------------- | ------ |
| TC-01 | A reservation must be between 1 and 31 nights. Price is $200 per night plus a one-time $50 cleaning fee. | All requested dates are available. | Submit 1 guest for each stay length:<br>a) 31 nights (Jan 1 to Feb 1)<br>b) 32 nights (Jan 1 to Feb 2) | a) Booking confirmed, total **$6,250** (31 × $200 + $50).<br>b) INVALID error, no booking created, no dates reserved. | AI-generated and verified |
| TC-02 | A reservation must include between 1 and 12 guests. | All requested dates are available. Stay is 2 nights. | Submit the same stay with each guest count:<br>a) 12 guests<br>b) 13 guests<br>c) 0 guests | a) Booking confirmed (12 is the upper limit).<br>b) INVALID error (over the cap).<br>c) INVALID error (below the minimum).<br>No dates are reserved for b or c. | AI-generated and verified |
| TC-03 | Each guest over five costs an additional $25 per night. | All requested dates are available. | Book 3 nights (Mar 10 to Mar 13) with:<br>a) 5 guests<br>b) 6 guests | a) Total **$650** (3 × $200 + $50), no surcharge.<br>b) Total **$725** (3 × $200 + $50 + 1 × $25 × 3). The surcharge starts at guest 6. | AI-generated and verified |
| TC-04 | The checkout date is not counted as a reserved night. All requested nights must be available. | An existing confirmed booking covers Jun 10 to Jun 13 (nights of Jun 10, 11 and 12). | Submit a new booking for 2 guests:<br>a) Jun 8 to Jun 10 (checks out on the existing check-in date)<br>b) Jun 13 to Jun 15 (checks in on the existing checkout date) | a) Booking confirmed. Jun 10 is not a night of the new stay, so there is no conflict. Total $450 (2 × $200 + $50).<br>b) Booking confirmed. Jun 13 is not a night of the existing stay. Total $450. | AI-generated and revised |
| TC-05 | All requested nights must be available. Unavailable dates produce an unavailable error. | An existing confirmed booking covers only the night of Jul 12 (Jul 12 to Jul 13). All other dates are open. | Submit a booking for 2 guests, Jul 10 to Jul 15 (5 nights, so the blocked night is in the middle). | UNAVAILABLE error (distinct from the INVALID error). No booking is created, and Jul 10, 11, 13 and 14 stay available. | AI-generated and verified |

</details>


## Step 7: Reflect on Human and AI Responsibilities

Answer the following questions:

1. What did the LLM help you complete more quickly?
2. What information did the LLM misunderstand, overlook, or invent?
3. What knowledge did you need to evaluate its response?
4. What could happen if a tester used the response without reviewing it?
5. Which testing decisions should remain the responsibility of the tester?


The LLM helped me organize and accelerate test idea creation, since coming up with a bunch of tests from scratch takes time. It's a lot easier to edit than to approach a blank canvas. The LLM misunderstood when it did not have all the information. I don't think I had any hallucinations or issues. I don't think testing is a hard task for it. It goes without saying that if a tester used the Python test it would not have worked at all, since it had nothing to do with the application we are testing. The tester should be the manager, and the AI tool an intern, always. The AI tool receives and executes assignments, and at no point does the manager stop managing.
