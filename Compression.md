Compression helps to avoid excess recording by ignoring duplicate data.

Because Sensistory is designed specifically to work with sparse information, it can fill-in-the-blanks when you make queries where this data has been ignored.

Your **compression threshold** is the value that is used to determine if your data should be compressed. If the difference between your new value and your previously-recorded value is **less** than the threshold, your old value is kept.

To ensure that data isn't incorrectly interpolated, when your compression threshold is exceeded after compression has occurred, the system adds *two* records. One at the last attempted recording with the old value, and one with the new value.