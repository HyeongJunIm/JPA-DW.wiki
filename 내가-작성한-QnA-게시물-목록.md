<h1>📌MyWriterQnAList</h1>

✔️QnA 나의 작성글 목록
 
  - 페이징 처리리 통해 일정 리스트 항목 확인
  - 자신이 작성한 제목,내용을 확인할수 있으며 댓글수 확인 가능 
  - 해당글 클릭시 세부페이지로 이동 


🖥️ code
<details><summary>MypageApiController.java</summary>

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
</details>

<details><summary>QuestionRepositoryImpl.java</summary> 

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
                .offset(pageable.getOffset())
                .limit(pageable.getPageSize())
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

<details><summary>mywrite.javascript</summary>

```javascript
  import * as list from './module/list.js';
import * as page from './module/page.js';

$(document).ready(function (){
    let userId = $('.qnamain').data('userid');
    console.log(userId);
    list.list(0,userId,'mypgs','myWriteList',showUserQnAList);

  $('.list-contents-box').on('click','.list-content',function (){
        let id =$(this).data('id');
        window.location.href="/qna/qnaDetail/"+id;

  })



})








function showUserQnAList(result) {
    let text = '';
    let textInput = $('.list-contents-box');


    console.log(result.length);
    if (result.content.length === 0) {
        text = `
                    <div class="nonepage">
                        <div class="none-img-area">
                            <div class="none-img">
                                <img src="../img/b556fdf429d8de25c3acf62f8186ddb9.png"/>
                            </div>
                        </div>
                        <div class="nonetext-area">
                            <p>등록된 내용이 없습니다.</p>
                        </div>
                    </div>
                   
        `;

        $('.nonepage').css('display','block');
    }else{
        result.content.forEach(r => {

            text += `<div class="list-content" data-id="${r.id}">
                        <div class="list-content-title">${r.questionTitle}</div>
                        <div class="list-content-content">
                            <div  class="list-content-content-detail">
                                ${r.questionContent}
                            </div>
                        </div> 
                         `;
            text +=`<div class="list-content-etc">
                           <div class="list-content-id">
                            `;
            if(r.userFileId == 0){
                text += `
                  <div class="list-content-id-img"><img src="/mypg/img/b556fdf429d8de25c3acf62f8186ddb9.png" alt=""></div>
                                    `;

            }else if(r.userFileId != 0){

                    text += `
                    <div class="list-content-id-img"><img src="/mypgs/userImg?fileFullPath=${r.route + '/' + r.uuid + '_' + r.name}"  alt=""></div>
                                    `;

            }

            if(r.userNickName == null){
                text +=`
                      <span>${r.userAccount}</span>
                                    `;

            } else if(r.userNickName != null){
                text += `
                      <span>${r.userNickName}</span>
                                    `;
            }
            text +=`
                                </div>
                                <div class="list-content-reply">
                                    <span>댓글</span>
                                    `;
            if(r.commentCount == null) {
                text +=`
                <span class="reply-count">0</span>
                    `;
            }else if(r.commentCount != null){
                text +=`
                <span class="reply-count">${r.commentCount}</span>
                    `;
            }

            text +=`
                                </div>
                              
                            </div>
                            
                          </div>
                        </div>    
                            `;

        })

    }
    textInput.html(text);

    let paginations = $('.list-pagestion');
    page.pagination(result,paginations)
    paginations.find('a').on('click', function (e) {
        e.preventDefault();
        let userId = $('.qnamain').data('userid');
        const page = parseInt($(this).data('page'));
        list.list(page, userId,'mypgs','myWriteList', showUserQnAList);
    });


}





```
</details>



📸 view
<details><summary>MyWriterQnAList</summary>

![마이페이지 내가 작성한 qna글](https://github.com/HyeongJunIm/JPA-DW/assets/141614134/7142f2f3-c28e-42be-ae87-58689f81f787)
</details>