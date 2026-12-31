# Sophie Joseph Awad

**Computer and Communication Engineering** · Alexandria University · Class of 2028

I'm an engineering student interested in machine learning and computer systems. I like testing how small changes affect the way a system behaves, whether it's moving an image by two pixels or letting two customers order the last copy of a book.

## What changes when a digit moves?

In a team project, we compared two neural networks on handwritten digits from MNIST. We shifted each test image two pixels to the right and measured how often each model still identified the digit correctly.

| Model | Original accuracy | Shifted accuracy | Drop |
| :--- | ---: | ---: | ---: |
| Fully connected | **98.10%** | 85.34% | 12.75 pp |
| Convolutional | 97.24% | **88.89%** | 8.35 pp |

The fully connected model led on the original images. After the shift, the convolutional model took the lead despite having about **71 times fewer parameters**. We used different training settings, so I'd like to repeat the experiment with matched training schedules to isolate the effect of architecture.

## Systems projects

**Bookshop · MySQL, Node.js**  
I worked on database triggers, stored procedures, and the admin tools for managing books and publishers. One rule I helped implement creates a replenishment order when stock falls below a book's reorder threshold.

**xv6 kernel extensions · C, RISC-V**  
Our team extended the file system to support larger files using doubly indirect blocks. We also added a read-only page that lets a process look up its ID without a system call.

## Beyond engineering

As a GELFI volunteer, I work directly with children with disabilities, including blind children and children with Down syndrome, as well as children who have lost one or both parents. I help plan outings, lead games and activities, and take the children out for lunch. I also helped organize a week-long summer camp in Hurghada. I also enjoy explaining science to younger learners.

I speak Arabic, French, and English.
