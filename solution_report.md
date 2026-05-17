Task 1 — Business Domain
Selected Domain: Manufacturing

The manufacturing industry relies heavily on quality inspection processes to ensure products meet industry standards before reaching customers.

AI-powered automation can significantly improve inspection speed, consistency, and defect detection accuracy.


Task 2 — Business Problem Definition
Problem Statement

Manufacturing companies often inspect products manually to identify defects such as:

scratches
dents
stains
surface damage

Manual inspection is time-consuming and prone to human error.

Stakeholders

The main stakeholders are:

Factory operators
Quality assurance teams
Production managers
Customers
Current Traditional Process

Currently, workers visually inspect products on the production line.

This process:

requires human attention
is repetitive
becomes inconsistent over long shifts
Limitations of Current Process

Problems include:

Human fatigue
Missed defects
Slow inspection speed
High labor costs
Inconsistent quality standards

Task 3 — AI Task Type
Selected AI Task Type: Image Classification

The solution is an image classification problem because each product image belongs to one category:

normal
scratch
dent
stain

The AI system predicts the correct defect category from input images.

Why This Task Type is Suitable

Image classification is appropriate because:

The input data consists of images
Each image has one label
The goal is defect category prediction

No bounding boxes or segmentation masks are required.


Task 4 — Data Requirement Plan
Type of Data Needed

The system requires:

Product surface images
Defect labels
Production metadata (optional)
Structured or Unstructured Data
Unstructured Data
Images captured from factory cameras
Structured Data
Defect labels
Product IDs
Inspection timestamps
Input Features

Main input features:

Pixel values from images
Texture patterns
Surface appearance
Shape irregularities
Target Variable

The target variable is:

defect category

Possible labels:

normal
scratch
dent
stain
Data Collection Method

Data can be collected using:

Industrial cameras
Automated conveyor belt imaging systems
Existing quality inspection records
Data Quality Risks

Possible risks:

Blurry images
Incorrect labels
Imbalanced classes
Poor lighting conditions
Camera angle inconsistencies

Task 5 — Model Recommendation
Recommended Model: Convolutional Neural Network (CNN)

A CNN is recommended because CNNs are highly effective for image recognition tasks.

Why CNN is Suitable

CNNs:

Automatically learn visual features
Detect edges, textures, and defects
Preserve spatial image information
Perform well on manufacturing inspection tasks
Suggested Architecture

The proposed CNN architecture includes:

Convolution layers
ReLU activation
Max pooling
Flatten layer
Dense layers
Softmax output layer
Future Improvements

Advanced models may include:

Transfer learning
ResNet
EfficientNet
YOLO for object detection

Task 6 — Evaluation Plan
Technical Metrics

The solution can be evaluated using:

Accuracy
Precision
Recall
F1-score
Confusion matrix
Business Metrics

Business impact can be measured using:

Reduced defect rate
Faster inspection speed
Reduced labor costs
Increased production efficiency
Improved customer satisfaction
Possible Failure Cases

Potential failures include:

False defect detection
Missing subtle defects
Poor performance under bad lighting
Camera hardware failures
Human Validation Process

Human inspectors should review:

uncertain predictions
low-confidence predictions
edge cases

Human oversight ensures reliable quality control.


Task 7 — Responsible AI Considerations
Bias in Data

If training data lacks diversity, the model may perform poorly on:

new product types
unusual defects
different lighting conditions
Incorrect Predictions

False predictions may:

reject good products
allow defective products to pass inspection

This can increase operational costs.

Privacy Concerns

Factory data and production information must be securely stored.

Access control and data protection policies should be enforced.

Over-Reliance on AI

The company should not completely remove human inspectors.

AI should assist humans rather than fully replace them.

Impact on Workers

Automation may affect worker responsibilities.

Companies should provide:

AI training
reskilling opportunities
human supervision roles
Human Oversight

Human experts should monitor:

model performance
prediction quality
system failures

Regular audits are necessary.

 Task 8: Final Solution Summary
Final Solution Summary
Problem

Manual product inspection in manufacturing is slow, expensive, and inconsistent.

Proposed AI Solution

A CNN-based computer vision system will automatically classify product defects from images.

Required Data

The solution requires:

Product images
Defect labels
Inspection metadata
Recommended Model

Convolutional Neural Network (CNN)

Expected Business Impact

Expected benefits:

Faster inspections
Reduced costs
Improved quality control
Increased manufacturing efficiency
Risks and Mitigation
Risk	Mitigation
Incorrect predictions	Human review
Poor image quality	Better camera systems
Dataset bias	Diverse training data
Over-reliance on AI	Human oversight