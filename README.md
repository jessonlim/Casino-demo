# 👑 KingSpin Casino - Demo Website

A simple, single-page casino demo website to test payment gateway integration.

## Features

✅ **Single-file HTML** - Everything in one `index.html` file  
✅ **Payment Gateway Integration** - Connects to Railway-hosted payment API  
✅ **Real-time Deposit Tracking** - Polls API every 5 seconds for payment confirmation  
✅ **Local Storage** - Player ID, balance, and transaction history persisted locally  
✅ **Responsive Design** - Works on mobile and desktop  
✅ **Dark Casino Theme** - Navy blue (#0A1A3A) + gold (#C5A44E)  

## Tech Stack

- **HTML5** - Single-page structure
- **Tailwind CSS** - Via CDN (no build required)
- **Vanilla JavaScript** - No frameworks, no dependencies
- **LocalStorage API** - Client-side data persistence

## Payment Gateway API

**Base URL:** `https://web-production-4d5607.up.railway.app`

### Endpoints Used:

1. **Create Deposit**
   - `POST /api/v1/deposit`
   - Body: `{ amount: number, playerRef: string }`
   - Returns: Deposit ID, bank details, QR code

2. **Check Deposit Status**
   - `GET /api/v1/deposit/:id`
   - Returns: Current status (pending/confirmed/expired)

## Deployment Options

### Option 1: Local Testing (Simplest)

Just open the HTML file directly in your browser:

```bash
cd /data/.openclaw/workspace-alpha/casino-demo/
open index.html  # macOS
xdg-open index.html  # Linux
start index.html  # Windows
```

Or use a simple HTTP server:

```bash
# Python 3
python3 -m http.server 8000

# Node.js (if you have npx)
npx serve .

# PHP
php -S localhost:8000
```

Then visit: `http://localhost:8000`

### Option 2: Deploy to Netlify

1. Create a free account at [netlify.com](https://netlify.com)
2. Drag and drop the `casino-demo` folder into Netlify
3. Done! You'll get a public URL like `https://yoursite.netlify.app`

### Option 3: Deploy to Vercel

1. Install Vercel CLI (optional):
   ```bash
   npm i -g vercel
   ```

2. Deploy:
   ```bash
   cd /data/.openclaw/workspace-alpha/casino-demo/
   vercel
   ```

3. Or just drag and drop at [vercel.com/new](https://vercel.com/new)

### Option 4: Deploy to GitHub Pages

1. Create a new GitHub repo
2. Push the `index.html` file
3. Go to Settings → Pages
4. Select branch and save
5. Your site will be live at `https://yourusername.github.io/repo-name/`

### Option 5: Deploy to Railway (Same as Payment Gateway)

```bash
# Install Railway CLI
npm i -g @railway/cli

# Login and deploy
railway login
cd /data/.openclaw/workspace-alpha/casino-demo/
railway init
railway up
```

## Configuration

The payment gateway URL is configured at the top of the JavaScript section:

```javascript
const GATEWAY_URL = 'https://web-production-4d5607.up.railway.app';
```

To change it, edit line ~315 in `index.html`.

## How It Works

### 1. First Visit
- Generates a unique Player ID (e.g., `PLAYER_1743051234_ABC123DEF`)
- Stores it in localStorage
- Sets initial balance to RM 0.00

### 2. Making a Deposit
1. User enters amount (minimum RM 10)
2. Clicks "Deposit Now"
3. Frontend calls `POST /api/v1/deposit` with amount and player reference
4. API returns bank details and QR code
5. Frontend displays payment instructions
6. Frontend starts polling `GET /api/v1/deposit/:id` every 5 seconds

### 3. Payment Confirmation
- When API status changes to "confirmed":
  - Stops polling
  - Updates local balance
  - Saves transaction to localStorage
  - Shows success message
- If status is "expired" (after 30 minutes):
  - Stops polling
  - Shows expiration message
  - User can try again

### 4. Data Persistence
All data is stored in browser localStorage:
- `playerId` - Unique player identifier
- `balance` - Current player balance
- `deposits` - Array of all deposit transactions

**Note:** Clearing browser data will reset everything.

## Testing the Payment Flow

1. Open the website
2. Navigate to "Wallet"
3. Enter an amount (e.g., RM 50)
4. Click "Deposit Now"
5. You'll see:
   - Bank account details
   - QR code (if provided by API)
   - "Waiting for payment confirmation..." message
6. The page will automatically update when payment is confirmed by the gateway

## Browser Compatibility

✅ Chrome/Edge 90+  
✅ Firefox 88+  
✅ Safari 14+  
✅ Mobile browsers (iOS Safari, Chrome Android)

Requires JavaScript enabled and localStorage support.

## Security Notes

⚠️ **This is a DEMO for testing purposes only**

- No authentication (player ID is client-generated)
- Balance is stored client-side (can be manipulated)
- No server-side validation
- Payment gateway API is public (no auth required)

**DO NOT use in production without:**
- Proper backend authentication
- Server-side balance management
- Secure API authentication
- Database persistence
- SSL/TLS encryption
- Rate limiting
- Input validation

## File Structure

```
casino-demo/
├── index.html    # Complete website (HTML + CSS + JS)
└── README.md     # This file
```

## Customization

### Change Colors
Edit the CSS custom properties in the `<style>` section:
- Navy blue: `#0A1A3A`
- Gold: `#C5A44E`

### Change Casino Name
Search and replace "KingSpin Casino" in the HTML.

### Adjust Polling Interval
Change `POLL_INTERVAL` constant (default: 5000ms = 5 seconds).

### Modify Minimum Deposit
Change `min="10"` in the amount input field.

## Troubleshooting

### Deposits not showing up
- Check browser console for errors (F12)
- Verify payment gateway URL is correct
- Ensure API is running on Railway

### Payment stuck on "Waiting..."
- API might be down
- Check network tab in browser devtools
- Verify deposit ID exists in API

### Balance not updating
- Check localStorage in browser devtools
- Try clearing localStorage and refreshing

### CORS errors
- Payment gateway API must allow requests from your domain
- If testing locally, API should allow `http://localhost`

## Support

For payment gateway API issues, check the API service logs on Railway.

For website issues, check browser console for JavaScript errors.

---

**Built with ❤️ for payment gateway integration testing**
