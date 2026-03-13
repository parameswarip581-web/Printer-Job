# Printer-Job
Practice program 
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
class Queue:
    def __init__(self):
        self.front = None
        self.rear = None
    def enqueue(self, job):
        new_node = Node(job)
        if self.rear is None:
            self.front = self.rear = new_node
        else:
            self.rear.next = new_node
            self.rear = new_node
        print "Added job:", job
    def dequeue(self):
        if self.front is None:
            print "No jobs to process"
            return
        print "Processing job:", self.front.data
        self.front = self.front.next
        if self.front is None:
            self.rear = None
def display(self):
        if self.front is None:
            print "No pending jobs"
            return
        current = self.front
        print "Pending jobs:"
        while current:
            print current.data
            current = current.next
queue = Queue()
queue.enqueue("Doc1.pdf")
queue.enqueue("Image.png")
queue.enqueue("Report.docx")
queue.display()
queue.dequeue()
queue.display()
queue.enqueue("Presentation.pptx")
queue.display()
Output:
Added job: Doc1.pdf
Added job: Image.png
Added job: Report.docx
Pending jobs:
Doc1.pdf
Image.png
Report.docx
Processing job: Doc1.pdf
Pending jobs:
Image.png
Report.docx
Added job: Presentation.pptx
Pending jobs:
Image.png
Report.docx
Presentation.pptx
