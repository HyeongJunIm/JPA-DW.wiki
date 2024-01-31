![마이페이지 내가 작성한 qna글](https://github.com/HyeongJunIm/JPA-DW/assets/141614134/7142f2f3-c28e-42be-ae87-58689f81f787)


<details><summary>마이페이지 내가작선한 QnA글 목록 코드</summary>

-MypageApiController.java 
```java
   /**
     * 내가 작성한 QnA리스트 목록 조회
     * @param page
     * @param userId
     * @return
     */
    @GetMapping("/mypgs/myWriteList/{page}/{userId}")
    public Page<QuestionListDto> findQnAList(
            @PathVariable("page") int page, @PathVariable("userId") Long userId) {
        Pageable pageable = PageRequest.of(page, 5);
        Page<QuestionListDto> result = questionRepositoryCustom.findQnaListById(pageable, userId);


        return result;

    }




```

-QuestionRepositoryImpl.java 
```java
  /**
     * 내가 작성한 QnA글 조회 쿼리
     * @param pageable
     * @param userId 특정 유저 정보 필드
     * @return
     */
    @Override
    public Page<QuestionListDto> findQnaListById(Pageable pageable,Long userId) {

        Long count = getMypageCount(userId);

        List<Tuple> contents = jpaQueryFactory
                .select(
                        question.id,
                        question.questionTitle,
                        question.questionContent,
                        question.questionRd,
                        question.questionMd,
                        users.id,
                        users.userAccount,
                        users.userNickName,
                        jpaQueryFactory.select(

                                questionComment.count()
                        )
                                .from(questionComment)
                                .where(questionComment.question.eq(question))

                        ,
                        userFile.id.coalesce(0L),
                        userFile.route.coalesce("0"),
                        userFile.name.coalesce("0"),
                        userFile.uuid.coalesce("0"),
                        questionImg.id,
                        questionImg.questionImgRoute,
                        questionImg.questionImgUuid,
                        questionImg.questionImgName

                )
                .from(question)
                .leftJoin(question.users, users)
                .leftJoin(users.userFile,userFile)
                .leftJoin(question.questionImg,questionImg)
                .where( users.id.eq(userId))
                .orderBy(
                        question.id.desc()
                )
                .fetch();

        List<QuestionListDto> result = new ArrayList<>();


        for(Tuple tuple : contents){
            Long queId = tuple.get(question.id);
            if(!result.stream().anyMatch(
                    dto -> dto.getId().equals(queId))){

                QuestionListDto questionListDto =new QuestionListDto(
                        tuple.get(question.id),
                        tuple.get(question.questionTitle),
                        tuple.get(question.questionContent),
                        tuple.get(question.questionRd),
                        tuple.get(question.questionMd),
                        tuple.get(users.id),
                        tuple.get(users.userAccount),
                        tuple.get(users.userNickName),
                        tuple.get(8, Long.class),
                        tuple.get(9,Long.class),
                        tuple.get(10,String.class),
                        tuple.get(11,String.class),
                        tuple.get(12,String.class),
                        tuple.get(questionImg.id),
                        tuple.get(questionImg.questionImgRoute),
                        tuple.get(questionImg.questionImgUuid),
                        tuple.get(questionImg.questionImgName)
                );
                result.add(questionListDto);

            }

        }


        return new PageImpl<>(result, pageable, count);



    }


    /**
     * 페이징 처리를 위한 유저가 작성한 글 전체 갯수 조회
     * @param userId
     * @return
     */
    private Long getMypageCount(Long userId){

        Long count = jpaQueryFactory
                .select(question.count())
                .from(question)
                .where(question.users.id.eq(userId))
                .fetchOne();
        System.out.println(count);

        return count;

    }

```
</details>