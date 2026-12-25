# Co-authored commits

Git stores one author per commit. GitHub reads any further authors from trailer lines at the end of the commit message:

    docs: explain the weekly report

    Co-authored-by: NAME <ID+LOGIN@users.noreply.github.com>

There has to be a blank line before the trailer, and each extra author gets a line of their own.

GitHub links a trailer to an account when the email belongs to that account. Every account has a noreply address in the form shown above, which keeps real addresses out of the log. The ID is the `id` field at `https://api.github.com/users/LOGIN`.
