![Infra](ressources/diagrams/infra/infra_diagram_0.png)
- 1,2: Send the image to our http API
- 3: Store the image into S3 Bucket
- 4: Request image analysis to Rekognition
- 5,6: Gets image from S3 Bucket
- 7,8,9: Returns analysis results