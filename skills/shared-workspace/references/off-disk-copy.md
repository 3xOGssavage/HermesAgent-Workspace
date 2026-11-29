# Off-disk encrypted copy run-book (monthly)

Recurring human-side backup of the vault: a password-locked RAR5 archive in the owner's cloud drive, password in Bitwarden, same-PC unpack check as partial proof. Vault log gets one line per copy.

## Lanes

- Driving the pack (GUI or script) and verifying it: either agent, on owner word — no vault write involved.
- Password: typed live ONLY by the owner, never by an agent, never in chat. When driving a GUI, stop at the password dialog and hand over; resume after and verify.
- Filing the log line: the vault-writing lane (Neocoder build seat here), one atomic commit, pause after. Vault untouched by whoever drives the pack.
- Upload + Bitwarden save: owner hands (their accounts, their secret).

## Pack scope decision

Exclude the vault's own `backup/` rotation dir (copies of copies) unless the owner says whole-tree. Pack vault + diary + history. Verify counts after packing (49 vault + 14 diary here) and byte counts after any move.

## WinRAR settings (verified)

- Format RAR (RAR 5 is the default in modern WinRAR; ZIP uses weak legacy encryption).
- NEVER tick Delete files after archiving.
- Set password + tick Encrypt file names. RAR 5 means AES-256.
- If GUI typing into a field cannot be verified twice in a row, stop typing and repair afterward with file tools (e.g. move the finished archive to its place) instead of forcing input.

## Verification (read-only, no password needed)

- RAR5 magic bytes at file start: `52 61 72 21 1a 07 01 00`.
- Listing the archive without the password must demand a password and show nothing — that proves filename encryption.
- Same-PC unpack check: extract into a brand-new folder (never over the live tree), open 2 files, delete the check folder.
- Byte-identical move: compare size/hash before deleting any staging copy.

## Suspension pattern

If the owner blocks the second-machine test-open (or any recurring proof) for a long span: record `suspended until <date>` with what continues (uploads) and the partial proof in use — never silently drop the item. Dated suspension reads as a decision; silence reads as forgotten.