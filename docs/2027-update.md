# 2027 update: from unlimited upload to a protected archive

The original goal of this project was capacity: move a multi-TB photo library
through a spare Pixel into Google Photos at Original quality. In 2027 the
harder problem is not capacity, it is trust. A family archive that exists in
exactly one cloud account is one ransomware incident, one account lockout or
one accidental bulk delete away from being gone. This update adds the
protection layer on top of the existing pipeline without changing how the
pipeline itself works.

## 1. Immutable backups and ransomware posture

- Treat Google Photos as one copy, not the copy of record. The NAS remains
  the primary archive; Photos is the convenient access and sharing layer.
- Keep at least one copy that the everyday devices cannot write to. On the
  NAS that means a snapshot schedule with retention the main share cannot
  delete, or a second target (external drive, second NAS folder with
  append-only permissions) that the Pixel gateway and the family PCs mount
  read-only or not at all.
- Separate credentials per hop. The account that can delete on the NAS must
  not be the account the phones use daily, and the Google account holding
  the archive needs a hardware key or passkey plus a recovery path that does
  not depend on the same phone.
- Ransomware rule of thumb: if a compromised laptop can encrypt or delete a
  copy within its own permissions, that copy is not a backup, it is a mirror.
  At least one copy must fail that test.

## 2. Integrity verification

Upload success is not proof that the bytes survived. Add a verification pass
to the routine:

- The pipeline already tracks completed paths in `done.list`. Extend the
  habit: keep a manifest of file sizes and checksums (for example from
  `rclone hashsum` or a simple sha256 pass) for the NAS side, generated when
  a batch lands and stored next to the archive, not inside it.
- Quarterly, sample-verify: pick a random slice of the manifest, re-hash the
  NAS files, and open a few originals from Photos at full resolution to
  confirm the cloud copy is complete and readable.
- Watch for silent changes: a file whose size or hash changes without a
  matching edit in the library is a signal, not a nuisance. Investigate
  before the next sync propagates it.

## 3. Alignment with 3-2-1

The classic rule still holds and this setup can meet it honestly:

- 3 copies: NAS primary, Google Photos, and one offline or offsite copy
  (external drive stored away from the NAS, rotated on a schedule).
- 2 different media or platforms: local disks under your control plus a
  cloud platform you do not operate.
- 1 copy offsite: Photos covers this, and the rotated external drive covers
  it again without any account dependency.

The gap in the original design was the third copy and deletion protection.
Both are cheap compared to re-creating a family archive, which is
impossible.

## 4. The archive as a personal AI media library source, with privacy rules

A verified multi-TB family archive is exactly the kind of source personal AI
assistants want to index: faces, places, dates, search by content instead of
folder names. It can be done without handing the archive away:

- Index metadata, not originals. Let the assistant work on thumbnails,
  EXIF data and generated descriptions stored locally; originals stay on the
  NAS and are fetched only when a person asks for a specific photo.
- Keep the index local. A self-hosted index on the NAS or a home server
  means face recognition and content tags never leave the house. Cloud AI
  features that require uploading the full library are a trade, not a
  default.
- Per-person rules: children, guests and relatives appear in family photos
  without having agreed to AI processing. Practical baseline: no face
  identification of minors shared outside the family, no automatic posting
  or sharing of AI-generated selections, and a simple family agreement on
  what the assistant may search and what stays out of the index.
- Deletion must propagate: if a photo is removed from the archive, its index
  entries and derived thumbnails go with it. An AI index that remembers what
  the archive forgot is a privacy bug.
