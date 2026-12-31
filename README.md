# Sophie Joseph Awad

**Computer and Communication Engineering undergraduate**  
Alexandria University, Egypt · Expected graduation 2028

I'm interested in machine learning and computer systems. In machine learning, I’m especially curious about how well models generalize when their inputs change. In systems, I enjoy working on the rules that keep data consistent as applications update it.

## Selected academic projects

### Image classification and model robustness
*Python · PyTorch · MNIST*

Our team compared a fully connected network with a convolutional network on handwritten digits. We then shifted each test image two pixels to the right and measured the change in accuracy.

| Model | Original images | Shifted images |
| :--- | ---: | ---: |
| Fully connected | **98.10%** | 85.34% |
| Convolutional | 97.24% | **88.89%** |

The fully connected network performed better on the original images, but the convolutional network retained more accuracy after the shift. The models used different training settings, so the experiment leaves open how much of the difference came from architecture alone.

### Bookshop inventory and order processing
*MySQL · Node.js · Express*

I developed SQL triggers and stored procedures for inventory management and worked on the admin tools for books and publishers. One trigger automatically creates a replenishment order when stock falls below a book’s reorder threshold.

### xv6 kernel extensions
*C · RISC-V*

Our team added doubly indirect blocks to the xv6 file system to support larger files. We also mapped a read-only page into each process so it could retrieve its own ID without a system call.

## Technical skills

- **Languages** · Python, C, C++, Java, SQL
- **Machine learning** · NumPy, pandas, scikit-learn, PyTorch
- **Systems and databases** · Linux, MySQL, Docker
