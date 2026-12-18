# Visual Learning – Apache Spark Architecture

The following images are embedded directly using Markdown image syntax. When your Markdown renderer supports remote images, they will automatically appear in the generated PDF.

## 1. Complete Apache Spark Cluster Architecture

![Apache Spark Cluster Architecture](https://spark.apache.org/docs/latest/img/cluster-overview.png)

**What to understand from this diagram:**
- Driver Program coordinates execution.
- Cluster Manager allocates resources.
- Worker Nodes host Executors.
- Executors execute Tasks and maintain cached data.

**Source:** Apache Spark Official Documentation  
https://spark.apache.org/docs/latest/cluster-overview.html

---

## 2. DAG and Stage Execution

![Spark DAG and Stage Execution Explanation](https://cds.iisc.ac.in/wp-content/uploads/DS256.2017.L17.Spark_.Execution.pdf)

**Additional visual reference:**  
https://wforget.github.io/apache-spark-internals/scheduler/Stage/

Understand:
- How transformations form a DAG.
- How shuffle dependencies divide stages.
- How partitions become tasks.
- How tasks execute in parallel.

---

## 3. Spark Execution Monitoring

![Apache Spark Monitoring and Web UI](https://spark.apache.org/docs/latest/img/webui-jobs.png)

**Official documentation:**  
https://spark.apache.org/docs/latest/monitoring.html

Understand:
- Jobs tab.
- Stages tab.
- Executors tab.
- Task execution details.
- Shuffle read and write metrics.

---

## 4. Additional Visual Learning Resources

| Topic | Documentation |
|---|---|
| Cluster Architecture | https://spark.apache.org/docs/latest/cluster-overview.html |
| Job Scheduling | https://spark.apache.org/docs/latest/job-scheduling.html |
| Spark Monitoring | https://spark.apache.org/docs/latest/monitoring.html |
| RDD Programming | https://spark.apache.org/docs/latest/rdd-programming-guide.html |
| Spark Internals – Stages | https://wforget.github.io/apache-spark-internals/scheduler/Stage/ |

---

### Important: Markdown Image Rendering

Use this format whenever you want to add an image to your study documents:

```markdown
![Image Description](DIRECT_IMAGE_URL)
```

**For your PDF generation workflow:**
1. Keep image URLs in the Markdown source.
2. Ensure your Markdown-to-PDF tool supports remote image loading.
3. Enable network access during PDF generation.
4. Set image width to 100% with automatic height.
5. Preserve aspect ratio and avoid stretching diagrams.

**Note:** The Apache Spark architecture image above is a direct image URL from official Spark documentation. Other references include documentation pages and PDFs; they are learning resources, not all direct image files. Use direct PNG, JPG or WebP URLs for automatic image embedding.