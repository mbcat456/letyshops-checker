# letyshops checker

Multithreaded python account checker for letyshops.com. It logs in through the site's own XHR endpoint with an empty `_csrf_token` and `recaptcha_params` (the endpoint accepts them as long as the ip/session isn't flagged) and pulls the full account state.

It captures pending and approved balances in the account's native currency, the same balances converted to usd using live exchange rates, and whether a phone number is linked to the account.

### Features
- multithreaded login checking
- captures balancePending, balanceApproved and usd conversions via live exchange rates
- captures linked phone state (masked number, none, or unknown)
- detailed console ui with live stats (valid, invalid, errors)
- proxy support
- session resume
- saves valid hits cleanly to a text file

### Prerequisites
Python 3.10 or higher.

### Installation

1. Clone the repository or download the files.
2. Open a terminal in the folder and install the required python packages:

```bash
pip install -r requirements.txt
```

### Setup

Before running the checker, you need to set up your proxies and combo list.

Proxies:
create a file named proxies.txt in the same directory as the script. paste your proxies inside, one per line. the script supports standard formats:
- ip:port
- ip:port:user:pass
- http://ip:port
- http://user:pass@ip:port

if you only have one rotating proxy you can paste it directly at the prompt instead of using a file.

Accounts:
have a combo file ready (e.g., combo.txt) with your accounts formatted as email:password per line.

### Usage

Run the script from your terminal:

```bash
python letyshops_checker.py
```

The script will prompt you for a few things:
1. Accounts file: type the name of your combo file (e.g., combo.txt) and press enter.
2. Threads: how many concurrent login checks to run. default is 20.
3. Retries: the number of times an account can retry in case of a rate limit, captcha demand, or network error.
4. Timeout: request timeout in seconds. default is 20.
5. Proxy: paste a single rotating proxy, type the name of a proxies file, or press enter for none.

Once it starts, it will cycle through your proxies automatically. valid hits are printed to the console and appended to hits.txt in the same folder.

### Output format
When an account hits, it saves to hits.txt like this:

    email:password | balancePending = 1178.49 INR | balancePendingUSD = $12.31 | balanceApproved = 94.43 INR | balanceApprovedUSD = $0.99 | phone = +91********87

phone shows the masked number when linked, none when the page was read and no phone exists, and unknown when the page could not be read. bad credentials are saved to invalid.txt as plain email:password lines. exhausted retries are never saved.

### Notes
- If you get a lot of errors, your proxies are either dead or getting blocked. Rotating proxies are the best for this script, as after a few login attempts from the same ip the server starts demanding a recaptcha token (the response carries meta.captcha: true) and a fresh ip is the only way past it.
- The checker does not solve captchas. when the server demands one the attempt is classified as a retry, and with a rotating proxy the next attempt usually lands on a clean ip.
- phone = unknown is not the same as phone = none. only filter on none if you want accounts confirmed to have no phone.

### Critical info:
- No captcha solving has been implemented. the whole thing relies on the endpoint accepting empty tokens while the session is low risk, so the rotating proxy is effectively required for any real volume.


Cashout off this site can be done only on accounts without a phone number linked (no 2fa on redeeming) and enough money approved to withdraw, via bank or paypal. One bank address (e.g. iban) or one paypal account can only be used in one singular account and never again on the site, or they will flag you. Useful if you've got numerous paypal logs which will last over time.  
