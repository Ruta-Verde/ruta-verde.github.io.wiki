### Clerk ###
 * Cost
   * User Storage and API: up to 50,000 monthly active users (free). This includes signup by email and SSO.
   * SMS functionality: requires a Pro plan ($20/mo). Charge per OTP sms [to Peru] ($0.10/sms).
   * _[Clerk Pricing](https://clerk.com/pricing)_

### Supabase Auth ###
 * Cost
   * SMS functionality: Charge per OTP sms [to Peru] ($0.13697/sms) via MessageBird.
   * Email server: 3,000 emails per month for the first 12 months (free) then ($0.10 per 1,000 emails) via Amazon SES.




| Auth Provider | 1,000 mpy | 5,000 mpy | 10,000 mpy | 25,000 mpy |
|---------------|-----------|-----------|------------|------------|
| Clerk         | $340      | $740      | $1,240     | $2,740     |
| Supabase Auth + MessageBird     | $136      | $685      | $1,370     | $3,424     |
| Supabase Auth + Whatsapp (Twilio)     | $25      | $125      | $250    | $625     |
