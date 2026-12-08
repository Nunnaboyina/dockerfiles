ARG version
FROM almalinux:${version:-9}
ARG course="devops" \
    trainer="sivakumar" \
    duration="10hrs"
ENV course=${course} \
    trainer=${trainer}
RUN echo "Course = ${course} and Trainer = ${trainer}"
CMD ["sleep", "200"]