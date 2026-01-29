# cutter-apk

Hi everyone 👋

We’re discussing how to handle delete operations in our API.

Currently, we’re considering using a soft delete approach (e.g. deletedAt or isDeleted flag) instead of permanently removing records. The main concerns are:

Data recovery

Avoiding accidental data loss

Keeping query logic clean

For those who’ve implemented this before, what’s the recommended approach?
Are there any pitfalls we should be aware of?

Thanks in advance!