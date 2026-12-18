Accessing LSST DESC Resources at SLAC
=======================================

LSST DESC @ SLAC Atlassian Confluence
-------------------------------------
  
SLAC Confluence, including the
`DESC space <https://slac.atlassian.net/wiki/spaces/LSSTDESC>`__, is now hosted
on Atlassian Cloud. Logging in is a two-step process:

1. Log in with your **Atlassian account**.

If you see this icon in the top right corner of the page, please click it to trigger the Atlassian login:

   .. image:: https://github.com/user-attachments/assets/219aceb9-ca32-488f-9f11-7c1747f3a419
      :alt: Atlassian login icon

2. You are then redirected to the SLAC single sign-on (SSO) page, where you log
   in with your `federated (institutional) identity <https://lsstdesc.org/slac-auth/getting_started/slac_fed_login.html>`__, your `SLAC Guest account <https://lsstdesc.org/slac-auth/getting_started/slac_guest.html#logging-into-slac-confluence-with-a-slac-guest-account>`__,
   or your `SLAC Computing (AD/Windows) account <https://lsstdesc.org/slac-auth/getting_started/slac_account.html#how-to-log-into-slac-confluence-using-your-slac-computing-ad-account>`__.  If unsure about which type of account you have, 
   please see section below :ref:`lookup-spreadsheet`..


You must have a verified Atlassian account before you can get to the SLAC SSO step. `This page <https://lsstdesc.org/slac-auth/getting_started/atlassian_account.html>`__ explains how to create and verify one.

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
so you can check what SLAC has on record for you. Use your browser's search to find your name. The spreadsheet has two
columns:

**Atlassian username**
   The email address your Atlassian account must use. When you log in to
   Atlassian, or create a new Atlassian account, enter this email address.

**Name and credentials for SLAC login**
   Your name, followed in parentheses by the credentials you registered for
   logging in to SLAC SSO. For privacy, the username part is hidden and only the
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

If you do not appear in the spreadsheet, please search your email for a message with the subject line: Invitation to register with SLAC National Accelerator Laboratory.  If you find that email, please follow the instructions `here <https://lsstdesc.org/slac-auth/getting_started/slac_invite_sgg.html>`__.  
Otherwise, reach out on Slack ``#desc-help`` or email lsst-desc-help@slac.stanford.edu.



.. note::

   SLAC IT's documentation for this change is available in
   `KB0015519 <https://slacprod.servicenowservices.com/kb_view.do?sysparm_article=KB0015519>`__.



LSST DESC Publication Database (PubDB)
--------------------------------------

Visit the `PubDB website <https://lsstdesc.slac.stanford.edu/DESCPub/app>`__ and you will be redirected to the SLAC single sign-on (SSO) page, where you log in with your `federated (institutional) identity <https://lsstdesc.org/slac-auth/getting_started/slac_fed_login.html>`__, your `SLAC Guest account <https://lsstdesc.org/slac-auth/getting_started/slac_guest.html#logging-into-slac-confluence-with-a-slac-guest-account>`__, or your `SLAC Computing (AD/Windows) account <https://lsstdesc.org/slac-auth/getting_started/slac_account.html#how-to-log-into-slac-confluence-using-your-slac-computing-ad-account>`__.  If unsure about which type of account you have, please see section above :ref:`lookup-spreadsheet`..

LSST DESC Member Database
-------------------------

Visit the `DESC Member Database <https://srs.slac.stanford.edu/GroupManager/exp/LSST-DESC/protected/users.jsp>`__ website and you will be redirected to the SLAC single sign-on (SSO) page, where you log in with your `federated (institutional) identity <https://lsstdesc.org/slac-auth/getting_started/slac_fed_login.html>`__, your `SLAC Guest account <https://lsstdesc.org/slac-auth/getting_started/slac_guest.html#logging-into-slac-confluence-with-a-slac-guest-account>`__, or your `SLAC Computing (AD/Windows) account <https://lsstdesc.org/slac-auth/getting_started/slac_account.html#how-to-log-into-slac-confluence-using-your-slac-computing-ad-account>`__.  If unsure about which type of account you have, please see section above :ref:`lookup-spreadsheet`..
