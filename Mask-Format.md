# Mask Formats
`Slin.Masking` support two kinds for mask formats and a few specicial cases:
* `L2*3R2` style
* `##***##` style
* format ends with `@` is used to mask email address

Special style would be used to set null, empty, REDACTED or specific replacement. 

## Style with LEFT, RIGHT letter count to keep
Mask format contains 3 parts and special cases.

Basic format of 3 parts
* char count to keep for left
* char count for middle asterisk
* char count to keep for right

For example:

* `*`: mask all chars as '*'.
* `L2` : keep left 2 chars
* `R2` : keep right 2 chars
* `L4*`, same as L4
* `L4*4`: keep max 4 '*' after masking.
* `L4*R4`: Keep left 4 and right 4 chars.
* `L4*6R4`: keep left 4 and right 4 chars, and put 6 '*' at maximum in middle.
* `*6R4`

**Note:** the compose of these 3 parts are in order: Left , Middle and right. So such format is invalid: `R4*4`, `*` must be put before R and after `L`; or `*4L4`, `*` must be put after 'L4';

## Style using '#'
Another way, using '#' and '*', for example:

* `#*#`
* `##**`
* `##***###`: equals L2*3R3
* `*##`: equals*1R2
* `**##`

## Email
If you want to mask email, the domain part will be kept, the mask format is similar as above, the only different is that the format must ends with a @. For example:

`L3@` will get `Sha**@abc.com` for Shawn@abc.com
`*@` will get `*****@abc.com` for Shawn@abc.com

## Special cases
* `null`: set the value to null. NOTE `null` is not supported by `MaskFormatter` or `abc.Mask("null")`.
* `EMPTY`: set the value to empty
* `REDACTED`: mask the value to "REDACTED"
* `REPLACEMENT=`: mask the value by just replacement. For example:
  * `REPLACEMENT=`: same as `EMPTY`
  * `REPLACEMENT=REDACTED`: same as REDACTED
  * `REPLACEMENT=-----`: It will be replaced as "-----"
  * `REPLACEMENT=###`: It will be replaced as "###"

> NOTE: all the format here are **case-sensitive**, you should use `L` for left, but not `l`, so does `R` for right.