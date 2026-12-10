---
title: "Logging In to B1.church and the Member Portal"
sidebar_label: "Logging In"
description: "Sign in to your B1.church member portal with a password, single sign-on, or an emailed code, use two-factor codes, reset a forgotten password, and log out."
---

# Logging In

<div class="article-intro">

Logging in to B1.church gives you access to the member portal where you can see what is coming up for you, manage groups, give online, and use all of the tools your church has set up. This article covers how to sign in (with a password, single sign-on, or an emailed code), navigate your user menu, and log out.

</div>

## Training Video

<YouTube id="Y5dVC9D6cLs" title="Logging In and Installing the B1.church App" next="Updating Your Profile and Notifications" nextUrl="/docs/b1-church/getting-started/editing-your-profile" />

<div class="prereqs">
<h4>Before You Begin</h4>

- You need a ChurchApps account. See [Getting Started](./index.md) to create one.
- You need your church's B1.church URL (for example, `https://yourchurchname.b1.church`).

</div>

## How to Log In

1. Go to your church's B1.church URL (for example, `https://yourchurchname.b1.church`).
2. Click the **Login** button in the top-right corner of the header. If your church hasn't turned on the **Login** button for its website, go to `https://yourchurchname.b1.church/login` instead.
3. Enter your **email address** and **password**, or click **Continue with Google** or **Continue with Microsoft** when single sign-on is offered. If you'd rather not use a password, click **Email me a code** instead (see [Signing In With an Emailed Code](#signing-in-with-an-emailed-code)).
4. Click **Sign In**.

If you have turned on [two-factor sign-in](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), the next screen asks for a code. Enter the 6-digit code from your authenticator app, or one of your backup codes, and click **Verify Code**. The member portal asks for the code the same way, on a **Two-factor sign-in** screen with a **Verify code** button (and **Back to sign in** if you need to start over).

After signing in, you will be taken back to the page you were on before you clicked login. If you navigated directly to a member portal page while logged out, you will be returned to that page automatically after signing in.

## Signing In From the Member Portal

The member portal (`/mobile`) has its own sign-in screen. Tap **Sign In** on Home, the **More** page, or any screen that needs an account, enter your email and password (the eye icon shows or hides what you typed), and tap **Sign In**. From there you can also tap **Email me a code** to sign in without your password, **Forgot password?** to reset your password, or **Create an account** if you don't have one yet. Google and Microsoft sign-in are only offered on the website's login page. Wherever a screen asks for a 6-digit code, it submits on its own as soon as you type or paste all six digits.

If you try a password, ask for a sign-in code, or ask for a password reset code on an email that has no account, the portal says "We couldn't find an account with that email. Want to create one?" with a **Register** button that opens registration with your email filled in. When you register, the portal checks your email as soon as you leave the field: if your church already has you on file, your name is filled in and it says "We found your record at" your church -- "Complete registration to link your account." If an account already exists, it says "An account already exists for this email. Please sign in instead."

## Signing In With an Emailed Code {#signing-in-with-an-emailed-code}

If you don't remember your password, or just don't want to type it, you can sign in with a one-time code sent to your email. This works on your church's website login page, in the member portal, and on the B1 Admin login page.

1. On the sign-in screen, click **Email me a code**.
2. Enter the email address on your ChurchApps account and click **Send Code** (**Send code** in the member portal).
3. Check your email for a **6-digit code** and enter it.
4. Click **Sign In** (**Verify code** in the member portal). You are signed in.

If the code hasn't arrived, you can request another with **Resend code** after 30 seconds. To go back to your password, click **Sign in with password** (**Back to sign in** in the member portal). If you have [two-factor sign-in](../../b1-admin/profile/managing-profile.md#two-factor-sign-in) turned on, you still enter the code from your authenticator app afterward.

:::info
The code works once and expires after 10 minutes, and after five wrong tries you need to request a new one. If the code is wrong or has expired, you'll see a message saying so. Emailed codes only sign in to an existing account. If the email you enter has no account, no code is sent and the screen says "No account was found with that email. Please register to continue." (in the member portal, you get the **Register** prompt described above). [Create an account](./index.md) first, or check the address you typed. If no code arrives for an address that does have an account, check your spam folder.
:::

## Staying Signed In

You stay signed in on the same browser or installed app until you log out, even if you do not visit for a while -- your session is kept for up to about 30 days of inactivity. Signing in once also keeps you signed in when you move between your church's website and the member portal (`/mobile`), so you do not have to log in again in each place.

## Accessing the Member Portal

Once logged in, you can access the member portal by clicking on your **name** in the top-right corner of the page and selecting **Member Portal** from the menu. The member portal is where all of your personal church tools live, including your [Home dashboard](./navigating.md), [Me page](./me-page.md), [groups](../groups/index.md), [giving](../giving/index.md), and more.

## Your User Menu

After logging in, your name appears as a chip in the top-right corner. Click it to open a menu with the following options:

- **Member Portal** -- Go to your personal member portal dashboard.
- **Edit Profile** -- Opens two more choices: **Edit Account** (your login email, password, and two-factor settings, in B1 Admin) and **Edit Church Profile** (your profile in the member portal's [directory](../community/member-directory.md)).
- **Logout** -- Sign out of your account.

## Admin Access

If you are a church administrator with the appropriate permissions, you will also see an **Admin Portal** option in your user menu. Clicking it takes you to B1 Admin where you can manage your church's settings, people, groups, and content.

## Forgot Your Password

If you cannot remember your password:

1. Click **Forgot Password** on the login page (in the member portal, tap **Forgot password?**).
2. Enter the email address tied to your ChurchApps account and click **Reset** (**Send code** in the member portal).
3. Check your email for a message containing a **6-digit verification code**. The code is valid for 15 minutes.
4. Enter the code and click **Verify Code**. If it hasn't arrived, you can tap **Resend code** after 30 seconds.
5. Choose a new password (at least 8 characters), enter it a second time to confirm, and click **Sign In** (**Save & sign in** in the member portal). You are signed in with your new password.

:::tip
If the email has no account, no code is sent and the screen says so instead. If the code does not arrive within a couple of minutes, check your spam folder. After five incorrect attempts the code is locked — request a new one from the Forgot Password page if that happens.
:::

## Logging Out

To log out, click your **name** in the top-right corner and select **Logout**. You will be signed out and returned to the public site.
