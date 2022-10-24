Every message at the end of the loop - is saved into the Disk and then archived to PageBlobs.

## Messages Page

Each messages page contains 100_000 messages.

Page number 0 keeps 0       - 99_888 messages
Page number 1 keeps 100_000 - 199_999 messages
Page number 2 keeps 200_000 - 299_999 messages
etc

Each Message page file keeps information about messages in two parts:
 * TOC;
 * Sequence of Content

### TOC
TOC is a first 0..800255 bytes (800256 bytes total).
TOC is a sequence of struct (8 bytes)
```rust
pub struct MessageContentOffset {
    pub offset: usize,
    pub size: usize,
}
```

first 8 bytes locates the message offset and message size of #0 message on the page
second 8 bytes locates the message offset and message size of 1st message on the page;

Please consider that:
#0, 1st, 2and, 3rd etc number on the page means:

For instance:
* For page 0 - #0 message equals to message_id=0;
* For page 1 - #0 message equals to message_id=100_000;
* For page 2 - #0 message equals to message_id=200_000;

### Sequence of Content
Appends each time we append new message without and extra files
