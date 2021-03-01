## Soroban based

70% accuracy over 10mn for sums
70% accuracy over 10mn for mult (when exist)
70% accuracy over 10mn for div (when exist)

Extrapolation v0.1:
sums = 1450-kyu*150    (kyu <= 9, below 9th kyu only sums of 2 numbers with either each one or 2 digits)
mult = 1060-kyu*150    (kyu <= 6) 

| kyu | total sums | total mult | # digit sums | # digit mult |
|-----|------------|------------|--------------|--------------|
| 11  | 10         |            | 10s*1 digi   | N/A          |
| 10  | 20         |            | 10s*2 digi   | N/A          |
| 9   | 100        |            | 10s*10*1 digi| N/A          |
| 8   | 250        |            | 10s*2.5 digit| N/A          |
| 7   | 400        |            |              | N/A          |
| 6   | 550        |  160       |              | N/A          |
| 5   | 700        |            |              |              |

### 6th kyu: 550s +160m

10 sums of 15 numbers of 2 to 3 digits (with up to 10% negative numbers)
= 10 * 15 * 3 sums = 450 sums

+20 multiplications of 3 digits times 2 digits
= 20 * (6 multiplications + 3 sums) = 120 mult + 60 sums

+ 20 divisions of 4 digits by 2 digits
= 20 * (2 multiplications + 2 sums) = 40 mult + 40 sums

### 5th kyu ~ 700s + 300m
10 sums of 15 numbers of 3 to 4 digits ( with up 30% negative numbers)
= 10 * 15 * 4 = 600 sums

+20 multiplications of 3 digits times 3 digits or 4 times 2 digits
= 10 * (9 mult + 3 sums) + 10 * (16 mult + 4 sums) = 90m + 30s + 160m + 40s = 250m + 70s

+20 divisions of 5 digits by 3 digits
=20 * (3m + 3s) = 60m + 60s

### 4th kyu = 950s + 200m

10 sums of 15 numbers of 3 to 5 digits ( with up 30% negative numbers)
= 10 * 15 * 5 = 750s

+20 multiplications of 4 digits times 3 digits
= 20 * (12m + 12s)=140m + 140s

+20 divisions of 6 digits by 3 digits
= 20 * (3m + 3s) = 60m + 60s