Creating and Verifying Your Atlassian Account
=============================================

SLAC Confluence, including the
`DESC space <https://slac.atlassian.net/wiki/spaces/LSSTDESC>`__, is now hosted
on Atlassian Cloud. Logging in is a two-step process:

1. Log in with your **Atlassian account**.
2. You are then redirected to the SLAC single sign-on (SSO) page, where you log
   in with your federated (institutional) identity, your SLAC Guest account,
   or your SLAC Computing (AD/Windows) account.

You must have a **verified** Atlassian account before you can get to the SLAC
SSO step. This page explains how to create and verify one.

.. note::

   SLAC IT's documentation for this change is available in
   `KB0015519 <https://slacprod.servicenowservices.com/kb_view.do?sysparm_article=KB0015519>`__.

.. important::

   Your Atlassian account **must use the email address SLAC has on record
   for you**:

   * **SLAC employees:** your SLAC email address.
   * **Everyone else** (including SLAC Computing (AD) account holders who are
     not SLAC employees): the email address you used to complete the SLAC
     Guest Gateway invitation process.

   If you are unsure which email address SLAC has on record for you, look up
   your name in the spreadsheet described in :ref:`lookup-spreadsheet`.

.. contents:: On this page
   :local:
   :depth: 1


.. _lookup-spreadsheet:

Looking Up Your Details in the Spreadsheet
------------------------------------------

DESC maintains a
`lookup spreadsheet <https://docs.google.com/spreadsheets/d/1uCHBeVQkyjtecSJYF9JkUE6bJdRreimyOLBiL8v2xMI/edit?usp=sharing#gid=2124652020>`__
so you can check what SLAC has on record for you. Use your browser's search
(Ctrl+F, or Cmd+F on a Mac) to find your name. The spreadsheet has two
columns:

**Name and credentials for SLAC login**
   Your name, followed in parentheses by the credentials you registered for
   logging in to SLAC. For privacy, the username part is hidden and only the
   domain after the ``@`` is shown, for example::

      LastName, FirstName (@usp.br)

   The domain tells you which credentials to use at the SLAC single sign-on
   step:

   * **@slac.idp.cirrusidentity.com** means you have a **SLAC Guest
     account**. Choose **SLAC Guest** and log in with your SLAC Guest
     username and password. See :ref:`slac-guest-login`.
   * **@slac.stanford.edu** means you have a **SLAC Computing (AD)
     account** (this includes SLAC employees). Choose **SLAC Login** and log
     in with your SLAC AD/Windows credentials. See :doc:`slac_account`.
   * **Any other domain** (for example ``@usp.br``) means you registered a
     **federated identity** from that institution. Search for your
     institution and log in with your institutional credentials. See
     :doc:`slac_fed_login`.

**Atlassian username**
   The email address your Atlassian account must use. When you log in to
   Atlassian, or create a new Atlassian account, enter this email address.

If you do not appear in the spreadsheet, reach out on Slack ``#desc-help`` or
email lsst-desc-help@slac.stanford.edu.


If You Already Have an Atlassian Account
----------------------------------------

You may already have an Atlassian account if you have used other Atlassian
Cloud products (for example Jira Cloud, Trello, or Bitbucket). If that account
uses the **same email address** described above:

1. Visit an LSST DESC Confluence URL, such as the
   `DESC space <https://slac.atlassian.net/wiki/spaces/LSSTDESC>`__.
2. Enter your email address and your Atlassian password. If you normally sign
   in to Atlassian with Google, Microsoft, or another single sign-on option
   instead of a password, use that same option here.

Existing Atlassian accounts are normally already verified, so you should be
taken straight to the SLAC SSO page.


Creating a New Atlassian Account
--------------------------------

1. Visit an LSST DESC Confluence URL, such as the
   `DESC space <https://slac.atlassian.net/wiki/spaces/LSSTDESC>`__.
2. Enter your email address (the one SLAC has on record for you — see the box
   above).
3. If no Atlassian account exists for that email address, you will be taken to
   a sign-up page. Fill in the form to create your account.
4. Atlassian will send a **"Verify your email"** message to that address.
   Check your inbox, and your spam/junk folder if you don't see it.
5. Click the link in the email, or enter the code it contains into the
   Atlassian prompt.

Your account is now verified.


What "Verified" Means
---------------------

A verified Atlassian account is one where you have confirmed that you own the
email address it is registered to. Until you complete the verification step
above, you will not be able to get past the Atlassian login to the SLAC SSO
page, and you will not be able to access DESC Confluence.


Troubleshooting
---------------

* **The verification email never arrived.** Check your spam/junk folder. If
  you still can't find it, reach out on Slack ``#desc-help`` or email
  lsst-desc-help@slac.stanford.edu.

* **You forgot your Atlassian password.** Your Atlassian password is separate
  from your SLAC Guest, SLAC Computing, or institutional password. Reset it
  from the Atlassian login page, not from the SLAC sign-on page.

* **You are logged into the wrong Atlassian account, or the login keeps
  looping.** Your browser may already be signed into a different Atlassian
  account or have an old session. Try logging in from a private/incognito
  browser window.

* **Still stuck?** Reach out on Slack ``#desc-help`` or email
  lsst-desc-help@slac.stanford.edu.


Next Steps
----------

Once your Atlassian account is verified, follow the instructions for the type
of SLAC credentials you have:

* Federated (institutional) identity: :doc:`slac_fed_login`
* SLAC Guest account: :ref:`slac-guest-login`
* SLAC Computing (AD/Windows) account: :doc:`slac_account`
