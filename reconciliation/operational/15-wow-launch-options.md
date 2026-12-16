# WoW Launch Options 2560x1440 — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/WoW Launch Options 2560x1440_6a613141-bb74-83e8-98ab-50af6d652344.md` blob `bffbf02e3a7c48625cbe681b2f0b4ae2398c48a6`; raw blob `d32f82b03ae064658ba1c6b11f63669fea95f5ba`.
- Original Markdown `exported_chats/WoW Launch Options 2560x1440_6a613141-bb74-83e8-98ab-50af6d652344.md` blob `51c62a81ce6ba182732dbc5a303fcd7506684922`; raw blob `3579732012dc165fbe390e4ba48d2e98c71501a9` in original repo.
- 6/6 new and 14/14 old Markdown entries matched raw node text; raw active/total nodes 37/37 new, 37/37 old; 37 shared IDs. Older tool/progress details retained in source.
- 9 new / 9 old fenced blocks; 9 distinct new / 9 distinct old. 0 older-exclusive distinct fenced blocks; 0 blocks withheld conservatively from public derivative. Screenshot binaries not recovered; no visual revalidation.

## Findings

User requested persistent 2560x1440 120 Hz launch. Historical gamescope launch suggestion not independently confirmed. User supplied two screenshot references for macro, discussed repeated physical button presses and suppression of spell error messages; assistant proposed an alternative macro temporarily unregistering UI_ERROR_MESSAGE and restoring event and sound. Placeholder /use actions are incomplete; no tested canonical macro or addon. Preserve as historical client UX experiment, not autonomous targeting or gameplay automation.

## Original repository comparison

No matching dedicated launch-profile/macro file identified in original four repo tree. Relate to client-profile launch management; distinguish human-driven macro from read-only addon charter. Screen/image bytes not supplied.


## Recovered fenced artifacts, ordered

### new message 2, block 1

Raw node: `6525f9ea-88c4-4301-971d-618199e76e71`. Local paths withheld where present.

```text
gamescope -w 2560 -h 1440 -W 2560 -H 1440 -r 120 -f -- %command%
```

### new message 4, block 1

Raw node: `dbdb8f33-e751-41cd-b6b5-92a8f0c1bdb2`. Local paths withheld where present.

```text
#showtooltip
```

### new message 4, block 2

Raw node: `dbdb8f33-e751-41cd-b6b5-92a8f0c1bdb2`. Local paths withheld where present.

```text
/run a,b=SetCVar,"Sound_EnableErrorSpeech" a(b,0)
```

### new message 4, block 3

Raw node: `dbdb8f33-e751-41cd-b6b5-92a8f0c1bdb2`. Local paths withheld where present.

```text
/startattack
```

### new message 4, block 4

Raw node: `dbdb8f33-e751-41cd-b6b5-92a8f0c1bdb2`. Local paths withheld where present.

```text
/use
/use
/use
```

### new message 4, block 5

Raw node: `dbdb8f33-e751-41cd-b6b5-92a8f0c1bdb2`. Local paths withheld where present.

```text
/use 13
/use 14
```

### new message 4, block 6

Raw node: `dbdb8f33-e751-41cd-b6b5-92a8f0c1bdb2`. Local paths withheld where present.

```text
/script UIErrorsFrame:Clear()
```

### new message 4, block 7

Raw node: `dbdb8f33-e751-41cd-b6b5-92a8f0c1bdb2`. Local paths withheld where present.

```text
/run a(b,1)
```

### new message 6, block 1

Raw node: `8a90af61-677b-44a3-b245-b0099838feda`. Local paths withheld where present.

```text
#showtooltip
/run e=UIErrorsFrame;e:UnregisterEvent"UI_ERROR_MESSAGE";a,b=SetCVar,"Sound_EnableErrorSpeech";a(b,0)
/startattack
/use 13
/use 14
/use
/use
/use
/run e:RegisterEvent"UI_ERROR_MESSAGE";a(b,1)
```

