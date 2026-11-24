<!-- markdownlint-disable-file MD041 -->

[**GitHub**](https://github.com/) is a platform for storing, managing, and sharing code. You can use a personal GitHub account throughout your degree program to complete technical coursework, build a portfolio of projects, and demonstrate your technical skills to prospective employers.

To set up your GitHub account for STEM coursework, start at the step that best describes your situation:

1. I don't have a personal GitHub account. [**Create a new GitHub account**](#create-a-new-github-account).

2. I already have a personal GitHub account, but haven't set it for up for STEM coursework yet. [**Configure your GitHub account**](#configure-your-github-account).

3. I already set up my personal GitHub account for STEM coursework. [**Verify your GitHub account**](#verify-your-github-account).

4. I have not applied for GitHub Education benefits yet. [**Apply for benefits**](https://github.com/GC-STEM/soe/wiki/GitHub-Setup#apply-for-github-education-benefits-recommended).

## Table of Contents <!-- omit from toc -->

1. [Create a new GitHub account](#create-a-new-github-account)
2. [Configure your GitHub account](#configure-your-github-account)
3. [Verify your GitHub account](#verify-your-github-account)
4. [Apply for GitHub Education benefits (recommended)](#apply-for-github-education-benefits-recommended)
5. [Customize your GitHub profile (optional)](#customize-your-github-profile-optional)
6. [Learn more about GitHub (optional)](#learn-more-about-github-optional)
7. [Select a Professional GitHub Username](#select-a-professional-github-username)

## Create a new GitHub account

If you already have a free GitHub account, skip to [Configure your GitHub account](#configure-your-github-account). GitHub [*Terms of Service*](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#b-account-terms) allows only one free account per person.

Otherwise, follow the instructions below.

1. Go to [https://github.com/signup](https://github.com/signup).

2. Sign up for GitHub using one of the following methods:
   - **Continue with Google** (recommended for all users with a Gmail account)
   - **Continue with Apple** (recommended for macOS users without a Gmail account)
   - **Manually enter** the requested information. Use a personal email address and a strong, unique password.

3. Enter a professional username that you are comfortable sharing publicly. Click [Select a Professional GitHub Username](#select-a-professional-github-username) for additional guidance. Note your GitHub username, you may need it later.

4. Review GitHub’s [*Terms of Service*](https://github.com/site/terms) and [*Privacy Statement*](https://github.com/site/privacy), if desired. An AI chatbot can help you understand these documents. Just provide it with the URLs.

5. Click the **Create account** button.

6. If you did not use a **Continue with...** option, check your email inbox or junk mail folder for a verification message from GitHub. Follow the instructions in the verification email to complete the sign-up process.

## Configure your GitHub account

### Configure your GitHub email settings

1. Go to [https://github.com/settings/emails](https://github.com/settings/emails).

2. Sign in to GitHub, if prompted.

3. In the **Add email address** field, enter your `@snhu.edu` address and click **Add**.
   - *Optional*. Add other personal email addresses as backups, if desired.

   ![GitHub Email settings page](./assets/github/13_github_email_add.png)

4. Check your email inbox for a verification message from GitHub.
   - If you do not see a message for each email address added, check your Junk or Spam folder.
   - Click the **Verify email address** button in the message to confirm that you own the email address, or copy and paste the URL into your browser.
   - Repeat this step for each email address you added to your GitHub account.

   ![GitHub verification email](./assets/github/15_github_email_addresses.png)

5. Back in [GitHub > Settings > Emails](https://github.com/settings/emails), refresh the page to confirm that all email addresses are listed as verified.

6. **Optional**. Change your **Primary email address** from the list of verified addresses to the one you desire. This is the address that GitHub will use for notifications and other communications.

   ![GitHub primary email address settings](./assets/github/16_github_email_primary.png)

7. Scroll down and turn on **Keep my email addresses private**.

   ![GitHub Keep my email addresses private](./assets/github/17_github_email_private.png)

8. Remember your GitHub-provided public email address. You will need it to configure your development environment. The public email address will look similar to `123456789+your-username@users.noreply.github.com`. Note your GitHub public email address, you may need it later.

9. Turn on **Block command line pushes that expose my email**.

   ![GitHub block command line pushes that expose my email](./assets/github/19_github_email_block.png)

### Secure your GitHub account

GitHub requires users who contribute code to configure [two-factor authentication](https://docs.github.com/authentication/securing-your-account-with-two-factor-authentication-2fa/about-two-factor-authentication) (2FA). Two-factor authentication requires an additional form of verification when you sign in and helps protect your account if someone obtains your password.

1. Go to [https://github.com/settings/security](https://github.com/settings/security).

2. Under **Two-factor authentication**, click the **Enable two-factor authentication** button.

   ![GitHub enable two-factor authentication](./assets/github/22_github_security_enable_2FA.png)

3. Follow GitHub’s on-screen instructions to configure a two-factor authentication (2FA) method. This step is time-sensitive. One-time codes expire quickly.

   *TIP*. Use the same authenticator app you use for your SNHU account. This is usually the [Microsoft Authenticator](https://support.microsoft.com/authenticator/download-microsoft-authenticator) app from the [Apple](https://apps.apple.com/us/app/microsoft-authenticator/id983156458) or [Google Play](https://play.google.com/store/apps/details?id=com.azure.authenticator) stores.

   *WARNING*. Only enable SMS text messages authentication if you have no other option. SMS is less secure than other methods, such as an authenticator app or a security key.

4. Download or copy your recovery codes when prompted.

5. Store your recovery codes in a secure location separate from the device you normally use to sign in.

   *IMPORTANT*. Recovery codes can help you regain access to your account if you lose access to your normal authentication method. Store them securely. Do not save your only copy on a device that could be lost or damaged.

6. **Recommended**. Add a passkey if your device and browser support one.

> [!WARNING]
> Do not share your password, passkey, authentication codes, or recovery codes with anyone. Neither GitHub nor SNHU will ever ask you for this information. If someone asks for it, report the request to GitHub and SNHU immediately.

## Verify your GitHub account

Before continuing, use this checklist to confirm that your personal GitHub account is ready for STEM coursework. If an item is not complete, click its link to review or update the setting.

- [ ] **Account:** I can [sign in to GitHub](https://github.com/login) using my personal GitHub account, not an account managed by my employer.

- [ ] **Username:** My [GitHub username](https://github.com/settings/profile) is appropriate for professional use.

- [ ] **Email addresses:** My SNHU email address and at least one personal email address are listed and verified in [Email settings](https://github.com/settings/emails).

- [ ] **Primary email:** My preferred [primary email address](https://github.com/settings/emails) is selected for .

- [ ] **Email privacy:** I enabled **Keep my email addresses private** and **Block command line pushes that expose my email** in [Email settings](https://github.com/settings/emails).

- [ ] **Git commit email:** I located my GitHub-provided `noreply` email address in [Email settings](https://github.com/settings/emails) for use when configuring Git.

- [ ] **Account security:** Two-factor authentication (2FA) is enabled in [Password and authentication](https://github.com/settings/security).

- [ ] **Recovery codes:** I saved my [2FA recovery codes](https://github.com/settings/security) in a secure location where I can access them if I lose my device.

> [!IMPORTANT]
> Never share your GitHub password, authentication codes, passkeys, or recovery codes with anyone, including your instructor.

---

Congratulations! You have completed the required GitHub setup. You may continue with the following optional setup steps now or return to course setup tasks. See the [footer](_Footer) at the bottom on the page for navigation links back to your course wiki.

You may always revisit these optional steps later.

---

## Apply for GitHub Education benefits (recommended)

[**GitHub Education**](https://github.com/education) provides eligible students and faculty with free access to learning resources and professional development tools. Two important benefits for STEM coursework are free access to GitHub Copilot and additional GitHub Codespaces core hours. Click on your role to learn more.

- [Students](https://github.com/education/students)
- [Faculty](https://github.com/education/teachers)

> [!IMPORTANT]
> **GitHub Education benefits are recommended but entirely optional.**
>
> You do not need these benefits to complete your STEM coursework but they can provide useful tools and resources. Applications and benefits are managed directly by GitHub.
>
> SNHU cannot approve applications, change eligibility decisions, or provide technical support for GitHub Education benefits. For assistance, contact [GitHub Support](https://support.github.com/).
>
> GitHub Education benefits do not require you to purchase a GitHub subscription or add a payment method.

### Prepare to apply for benefits

SNHU students and teaching faculty may apply for GitHub for Education benefits. GitHub typically requires proof of enrollment or teaching assignment.

#### Students

Before applying for [GitHub Education for Students](https://github.com/education/students), obtain an **Enrollment Certificate** from SNHU. GitHub may request this document to verify your current enrollment, particularly if you are first-term student or returning from a break.

1. Sign in to [mySNHU](https://my.snhu.edu/my.policy)..

2. Under **Self-Service > Academics**, find the **Request/Review Enrollment Verification** link.

3. Follow the instructions to obtain your **Enrollment Certificate**.

4. Save the certificate to your computer so it is available if GitHub requests proof of enrollment.

For additional information, see SNHU's [**Enrollment Verification Instructions**](https://www.snhu.edu/-/media/files/pdfs/enrollment-verification-request.pdf).

**GitHub documentation:**

- [Apply to GitHub Education as a student](https://docs.github.com/en/education/about-github-education/github-education-for-students/apply-to-github-education-as-a-student)

#### Faculty

SNHU faculty members may apply for [GitHub Education for Teachers](https://github.com/education/teachers). GitHub will require a verified school-issued email address and proof that you are currently assigned to a teaching role.

{{SME TODO: Develop a self-service process for faculty to obtain verification documents from SNHU. Potential options include teaching assignment letter, dedicated letter, or Brightspace process.}}

Faculty should follow GitHub's application instructions and provide the requested proof of current employment or affiliation.

**GitHub documentation:**

- [Apply to GitHub Education as a teacher](https://docs.github.com/en/education/about-github-education/github-education-for-teachers/apply-to-github-education-as-a-teacher)

### Complete GitHub billing information

GitHub may ask applicants to complete their billing name and address to support verification of their academic affiliation.

If requested:

1. Go to [**Payment information**](https://github.com/settings/billing/payment_information).

2. If prompted, sign in using the method you used when creating your GitHub account.

3. Edit your billing name and address so it matches your school documentation exactly.

4. Click the **Save billing information** button.

> [!WARNING]
> **You do not need to add a payment method to apply for free GitHub Education benefits.**
>
> Do not add a credit card or other payment method unless you intentionally want to purchase services.
>
> Paid services are not required for your GitHub account setup or coursework.

### Apply for benefits

1. Go to your [**Education Benefits**](https://github.com/settings/education/benefits).

2. Sign in to GitHub, if prompted.

3. Under **GitHub Education**, click the **Start an application** button.

4. Identify your academic status as a student or faculty member, as applicable.

5. Follow the on-screen instructions and provide the requested information or verification documents.

6. Submit your application.

7. Return to [**Education benefits**](https://github.com/settings/education/benefits) every few days to review your application status. Process may take longer during peak periods.

> [!IMPORTANT]
> If your application is not approved, review the explanation provided by GitHub before reapplying. Your academic verification documents should be clear, current, and consistent with your application information.
>
> Neither SNHU nor your instructor can approve applications, change eligibility decisions, or provide technical support for GitHub Education benefits. For assistance, review [FAQ](https://github.com/orgs/community/discussions/111352) or  contact [GitHub Support](https://support.github.com/).

## Customize your GitHub profile (optional)

The profile-customization step below can help you begin building a professional GitHub presence, but it is not required unless course activities specifically require it.

1. Go to [https://github.com/settings/profile](https://github.com/settings/profile).

2. Sign in to GitHub, if prompted.

3. **Optional**. Add or change profile information that you wish to share publicly. Remove any information you do not want to be public. For example, you can add or remove:
   - An avatar image;
   - A brief bio;
   - Links to your social media;
   - A [profile README](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme) (advanced);
   - Click the **Update profile** button to save your changes.

   For an example user profile with custom README, see [Petey Penmen's profile](https://github.com/petey-penmen).

4. Scroll down to **Contributions & activity**.

   1. Consider leaving the **Make profile private and hide activity** checkbox unchecked. Checking this box only hides your activity and social information, such as your contribution graph, achievements, activity feed, organization memberships, and follower information. It does not make public repositories private or hide the profile information noted above. It can help to build a history of GitHub activity that employers look for.

   2. Consider checking the **Include private contributions on my profile** checkbox. This lets your GitHub contribution graph reflect work you do in private repositories (e.g., course assignments) without revealing the repositories or their contents.

   3. Click the **Update preferences** button to save your changes.

5. Scroll down to **Profile settings**.

   1. Check the **Show Achievements on my profile** checkbox, if desired. This lets your GitHub profile display badges for achievements you earn.

   2. Click the **Update preferences** button to save your changes.

6. If your preferred spoken language is not English, scroll down to **Trending settings** and update your **Preferred spoken language**, if desired, and **Save Trending settings**.

## Learn more about GitHub (optional)

### Learning Objectives

- Understand the difference between Git and GitHub
- Explain the GitHub flow
- Open and merge a pull request
- Create a repository

**Prerequisites**: Completion of [**Understanding Git and Version Control**](https://github.com/github-education-resources/teacher-toolbox/blob/main/Learning-Pathways/Version-Control-Git.md) or basic understanding of Git and version control

### Recommended Pathway

- **Watch YouTube Video**: [What is GitHub?](https://www.youtube.com/watch?v=pBy1zgt0XPc)
- **Complete MS Learn Module**: [Introduction to GitHub](https://learn.microsoft.com/training/modules/introduction-to-github/). This includes a GitHub skilling exercise to do the following:
  - Create a branch
  - Commit a file
  - Open a pull request
  - Merge your pull request
- **Watch YouTube Video**: [How to create your first GitHub repository: A beginner's guide](https://www.youtube.com/watch?v=-RZ03WHqkaY&list=PL0lo9MOBetEFcp4SCWinBdpml9B2U25-f&index=3)
- **Read GitHub Docs**: [Quickstart for repositories](https://www.youtube.com/watch?v=-RZ03WHqkaY&list=PL0lo9MOBetEFcp4SCWinBdpml9B2U25-f&index=3)
- **Watch YouTube Video**: [How to upload files and folders to GitHub](https://www.youtube.com/watch?v=-RZ03WHqkaY&list=PL0lo9MOBetEFcp4SCWinBdpml9B2U25-f&index=3)
- **Read GitHub Docs**: [Adding a file to a repository](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)

**Source**: [GitHub Foundations for Non-Developers](https://github.com/github-education-resources/teacher-toolbox/blob/main/Learning-Pathways/GitHub-Foundations-Non-Developers.md)

## Select a Professional GitHub Username

Your **GitHub username** is your public identity on GitHub. Choose a username that you will be comfortable sharing professionally for many years.

Your username becomes part of your GitHub profile address, repository URLs, and other places where you use Git and GitHub. You may also include your GitHub profile on your résumé, CV, LinkedIn profile, personal website, or job applications. In technical and computational fields, employers may view your GitHub profile as part of your professional portfolio.

### GitHub Usernames Are Public

Anyone may see your GitHub username when you:

- Share your GitHub profile
- Create a public repository
- Contribute to a public repository
- Participate in an open-source project
- Share a repository with an instructor, tutor, or employer
- Include your GitHub profile on a résumé, CV, LinkedIn profile, personal website, or job application

Making your GitHub profile private does not hide your username or make public repositories private.

### Characteristics of a Good GitHub Username

Consider how Petey Penmen, the SNHU mascot, might choose a professional GitHub username.

A good username is:

- **Professional.** Use your real or preferred professional name when possible.
- **Clear.** Make it easy to read, spell, and recognize.
- **Brief.** Keep it reasonably short.
- **Timeless.** Choose a username that will still be appropriate after graduation.
- **Distinctive.** Select a version that distinguishes you from other GitHub users without revealing private information.

| Good Example   | Why It Works                                            |
| -------------- | ------------------------------------------------------- |
| `peteypenmen`  | Uses a full name and is easy to remember                |
| `petey-penmen` | Separates the names for readability                     |
| `ppenmen`      | Uses an initial and last name                           |
| `peteyjpenmen` | Adds a middle initial without using private information |

### If Your Preferred Username Is Taken

Your first choice may already belong to another GitHub user. Try professional variations in this order:

1. Add your middle initial or middle name
2. Use your first initial and last name
3. Add a hyphen between parts of your name
4. Reverse the order of your first and last names
5. Add a brief professional term only if it reflects a long-term interest or identity

For example, if `petey-penmen` is unavailable, Petey could try:

- `peteyjpenmen`
- `petey-j-penmen`
- `ppenmen`
- `penmen-petey`

Avoid adding random numbers just to make a username available. If numbers are necessary, use a combination that does not reveal personal information and will remain professional.

> [!TIP]
> Before creating your account, say the username aloud and imagine placing it on a résumé. Choose another option if it is difficult to explain, spell, or share professionally.

### Usernames to Avoid

Avoid usernames that include:

- Birth years or graduation years
- Student identification numbers
- Birth dates, phone numbers, addresses, or other private information
- Random numbers when a name-based alternative is available
- Slang, jokes, or internet memes
- Offensive or inappropriate language
- Nicknames that may appear unprofessional
- Temporary interests that you may outgrow

Examples to avoid:

- `petey-penmen2007`
- `coolguy99`
- `xXPeteyMasterXx`
- `gamergal123`

> [!IMPORTANT]
> Choose a username that you will be comfortable sharing professionally throughout college and your career.

### Where Your Username Appears

Suppose Petey Penmen selects `petey-penmen`.

| Use Case       | Example                                     |
| -------------- | ------------------------------------------- |
| GitHub profile | `https://github.com/petey-penmen`           |
| Repository URL | `https://github.com/petey-penmen/it140`     |
| Git clone URL  | `https://github.com/petey-penmen/it140.git` |

### GitHub Username and Git Identity

Your GitHub username and Git author information serve different purposes.

- Your **GitHub username** identifies your GitHub account, such as `petey-penmen`.
- Your **Git author name** identifies you as the person who created a commit, such as `Petey Penmen`.
- Your **Git author email** helps GitHub associate your commits with your GitHub account.

You should normally use your real or preferred professional name—not your GitHub username—as your Git author name.

For example:

```text
GitHub username: petey-penmen
Git author name: Petey Penmen
```

A professional Git author name makes commit history easier for instructors, tutors, collaborators, and prospective employers to understand. It also helps reviewers connect your work with the name on your résumé or job application.

Using your GitHub username as your Git author name is acceptable when the username is already a clear version of your name. However, matching the two does not provide an additional technical benefit. GitHub normally uses the commit email address—not an exact match between the author name and username—to associate commits with an account.

Later, you will configure Git with your professional author name and the private `noreply` email address provided by GitHub.

For Petey Penmen, the recommended Git author name would be:

```text
Petey Penmen
```

### Recommendation

Choose a professional version of your real or preferred name whenever possible. If your first choice is unavailable, try a middle initial, an initial-and-last-name format, or another clear name-based variation.

For Petey Penmen, `petey-penmen` is a strong choice because it is easy to read, professional, and appropriate for both academic and future career use.

Return to [Create a new GitHub account](#create-a-new-github-account)
