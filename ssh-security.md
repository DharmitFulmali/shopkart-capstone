# SSH Security Setup -- Shopkart Capstone

## 1. What this setup is for

SSH (Secure Shell) is a secure way to connect to a Linux server from
another computer.

For this project, the **host computer** is the computer we use to manage
the server, and the **virtual machine (VM)** is the server itself.

We configured SSH so that:

-   The project administrator can connect using a personal SSH key.
-   Signing in with an account password is disabled.
-   Direct login as the powerful `root` account is disabled.
-   The application account, `appuser`, cannot be used for SSH login.

These settings reduce the chance of someone gaining access by guessing a
password or trying to sign in directly as the system administrator.

## 2. The difference between the two computers

  -----------------------------------------------------------------------
  Term                                Meaning in this project
  ----------------------------------- -----------------------------------
  Host computer                       Our main Ubuntu computer, used to
                                      manage the VM

  Virtual machine (VM)                The separate Ubuntu server named
                                      `shopkart-web`

  SSH client                          The computer that starts the
                                      connection (the host)

  SSH server                          The computer that accepts the
                                      connection (the VM)
  -----------------------------------------------------------------------

The SSH key was created on the host because that is where the
administrator starts the connection.

## 3. How SSH keys work -- in simple terms

SSH key authentication uses two matching keys:

-   **Private key:** Kept safely on the host computer. It should not be
    shared or copied to the server.
-   **Public key:** Copied to the VM. It tells the VM which key is
    allowed to connect.

Think of the public key as a list of approved visitors and the private
key as the proof that the visitor is who they claim to be. The VM checks
that proof when a connection is attempted.

For this project, we created an Ed25519 key pair:

-   Private key: `~/.ssh/id_ed25519_shopkart`
-   Public key: `~/.ssh/id_ed25519_shopkart.pub`

The private key stays on the host. Only the public key was added to the
VM.

**Security note:** Anyone who obtains the private key may be able to
connect as the account associated with it. Keep it private and protect
it with a passphrase.

## 4. Why the first key-copy attempt did not work

The first attempt to copy the new public key using `ssh-copy-id` was
rejected. The VM was already configured to reject password-based
sign-in, and the new key had not yet been approved by the VM.

The VM already had a separate RSA public key installed by Multipass.
This is used by Multipass for its own VM-management connection; it was
not the personal key created for this project.

We kept that existing key and added our new public key as an additional
approved key. We did not replace the existing entry.

The public key was first copied into the project folder on the host,
then transferred to the VM and added to the `ubuntu` user's SSH
approved-key list:

`~/.ssh/authorized_keys`

This file can contain more than one approved public key. Keeping the
existing entry meant the Multipass management access was not
deliberately removed while adding the project administrator's key.

## 5. SSH access checks

The following checks were completed:

  -----------------------------------------------------------------------
  Check                   Result                  What it means
  ----------------------- ----------------------- -----------------------
  Connect to VM as        Passed                  The project
  `ubuntu` using the new                          administrator can
  Ed25519 key                                     connect using the
                                                  approved key

  Connect as `appuser`    Rejected as expected    The application account
  using that key                                  is not an administrator
                                                  login account and has
                                                  no approved SSH key

  Password-based SSH      Disabled                SSH does not allow
  login setting                                   account-password
                                                  sign-in

  Root SSH login setting  Disabled                Direct remote sign-in
                                                  as `root` is blocked

  Public-key              Enabled                 Approved SSH keys can
  authentication setting                          be used

  SSH configuration       Passed                  No syntax error was
  validation (`sshd -t`)                          reported in the SSH
                                                  configuration

  New SSH connection      Passed                  The updated settings
  after restarting SSH                            did not prevent the
                                                  administrator from
                                                  connecting
  -----------------------------------------------------------------------

## 6. SSH security settings

A small configuration file was created inside the VM:

`/etc/ssh/sshd_config.d/00-shopkart-security.conf`

It contains:

``` text
PermitRootLogin no
```

The VM's effective SSH settings were checked and showed:

``` text
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
```

In plain language:

-   `permitrootlogin no`: Nobody can connect remotely using the `root`
    account.
-   `pubkeyauthentication yes`: SSH key sign-in is allowed.
-   `passwordauthentication no`: SSH password sign-in is not allowed.

Before restarting the SSH service, the configuration was checked with
`sudo sshd -t`. The service was then restarted, and a second SSH
connection was successfully tested while the original session remained
open.

Keeping the original session open during this test was important: if the
new settings had blocked access, the existing session would still have
been available to investigate and correct the problem.

## 7. Important distinction: administrator account vs application account

The VM has two different purposes for accounts:

-   `ubuntu` is the account used by the administrator to manage the
    server.
-   `appuser` is the restricted account intended to run the Shopkart
    application.

The application should run with only the permissions it needs. It should
not need administrator access just to serve the website. For that
reason, `appuser` was created without `sudo` permission and is not
intended for SSH login.

This separation limits the damage that could happen if the application
itself ever has a security problem.

## 8. Current outcome

The SSH security task for the Shopkart capstone is complete:

-   [x] Created a dedicated Ed25519 SSH key pair on the host.
-   [x] Kept the private key on the host.
-   [x] Added the public key to the VM without replacing the existing
    Multipass key.
-   [x] Confirmed key-based login as `ubuntu`.
-   [x] Confirmed `appuser` SSH login is rejected.
-   [x] Disabled password-based SSH login.
-   [x] Disabled direct root SSH login.
-   [x] Validated the SSH configuration.
-   [x] Restarted SSH and tested a fresh connection.

## 9. Useful lesson

A secure server should not give every account the same level of access.

The administrator needs a secure way to manage the server. The
application only needs enough permission to run the application. Using
separate accounts and SSH keys helps keep those responsibilities apart.
