# Zolderdo Consulting

## Contact form

Set these public variables in `.env.local` for development and in the hosting
environment before building for deployment. Use the existing Zolderdo form code
and the reCAPTCHA Enterprise website key configured in SiSH.

```dotenv
NEXT_PUBLIC_SISH_FORM_ENDPOINT=https://form-mailer.kellenwiltshire.com/api/forms/YOUR_FORM_CODE
NEXT_PUBLIC_RECAPTCHA_SITE_KEY=YOUR_RECAPTCHA_ENTERPRISE_SITE_KEY
```

Allow the website origin in SiSH Form Mailer and register the hostname on the
reCAPTCHA key. After deployment, send a test submission and confirm it reaches
the Zolderdo Consulting inbox.
