FROM quay.io/jupyter/pyspark-notebook:spark-3.5.0

USER root

# Docker image asli memiliki user `jovyan`,
# sehingga kita ubah menjadi `godiva`
ENV NB_USER=godiva
ENV CHOWN_HOME=yes

# Dependensi sistem: MySQL client untuk Doris (lab 4)
RUN apt-get update && apt-get install -y --no-install-recommends \
      default-mysql-client \
      libmysqlclient-dev \
      curl \
    && rm -rf /var/lib/apt/lists/*

# Memasang pyspark yang kompatibel
# Berikut adalah workaround untuk proses instalasi
# yang terkendala pada jaringan internal Docker
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --cache-dir=/root/.cache/pip \
      pyspark==3.5.9 \
      kafka-python==2.0.2 \
      cassandra-driver==3.29.2 \
      mysql-connector-python==9.0.0 \
      SQLAlchemy==2.0.36 \
      pymysql==1.1.1 \
      pandas==2.2.3 \
      pyarrow==17.0.0 \
      matplotlib==3.9.2 \
      seaborn==0.13.2 \
      scikit-learn==1.5.2

# Arahkan pyspark ke lokasi instalasi pyspark
ENV SPARK_HOME=/opt/conda/lib/python3.11/site-packages/pyspark

# JAR connectors
ENV SPARK_JARS_DIR=/opt/spark-connectors
RUN mkdir -p $SPARK_JARS_DIR && cd $SPARK_JARS_DIR && \
    curl -fLO https://repo1.maven.org/maven2/org/apache/spark/spark-sql-kafka-0-10_2.12/3.5.9/spark-sql-kafka-0-10_2.12-3.5.9.jar && \
    curl -fLO https://repo1.maven.org/maven2/org/apache/spark/spark-token-provider-kafka-0-10_2.12/3.5.9/spark-token-provider-kafka-0-10_2.12-3.5.9.jar && \
    curl -fLO https://repo1.maven.org/maven2/org/apache/kafka/kafka-clients/3.5.2/kafka-clients-3.5.2.jar && \
    curl -fLO https://repo1.maven.org/maven2/org/apache/commons/commons-pool2/2.11.1/commons-pool2-2.11.1.jar && \
    curl -fLO https://repo1.maven.org/maven2/com/datastax/spark/spark-cassandra-connector_2.12/3.5.1/spark-cassandra-connector_2.12-3.5.1.jar && \
    curl -fLO https://repo1.maven.org/maven2/com/datastax/spark/spark-cassandra-connector-assembly_2.12/3.5.1/spark-cassandra-connector-assembly_2.12-3.5.1.jar && \
    curl -fLO https://repo1.maven.org/maven2/com/mysql/mysql-connector-j/8.4.0/mysql-connector-j-8.4.0.jar

# Membaca JAR connector pada lokasi ditentukan
ENV PYSPARK_SUBMIT_ARGS="--jars /opt/spark-connectors/*.jar pyspark-shell"