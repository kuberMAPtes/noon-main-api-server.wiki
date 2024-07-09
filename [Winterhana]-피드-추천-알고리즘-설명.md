## 1. 개요
간단한 피드 추천 알고리즘을 제작하기 위해 `Apache Mahout`이라는 라이브러리를 사용하였습니다.  
라이브러리를 사용함으로써 코드의 양 자체는 적은 편이니 간단하게 서술하겠습니다.

## 2. 준비
### 1. 의존성 추가
`pom.xml`에 다음과 같이 Mahout 관련 내용을 추가합니다.
```
<!-- https://mvnrepository.com/artifact/org.apache.mahout/mahout-integration -->
<dependency>
    <groupId>org.apache.mahout</groupId>
    <artifactId>mahout-integration</artifactId>
    <version>0.13.0</version>
</dependency>

<!-- https://mvnrepository.com/artifact/org.apache.mahout/mahout-mr -->
<dependency>
    <groupId>org.apache.mahout</groupId>
    <artifactId>mahout-mr</artifactId>
    <version>0.13.0</version>
</dependency>
```

### 2. 데이터 추가
데이터의 주제는 "사용자가 좋아요를 누른 피드의 태그 개수" 를 가져오는 것입니다. 이를 위한 SQL 문은 다음과 같습니다.  
이 데이터는 FeedStatisticsService을 통해 가져옵니다.

```
<select id = "getMemberLikeTag" resultMap="memberLikeTagMap">
    SELECT z.member_id, r.tag_text, COUNT(*) as tag_count FROM zzim z
    INNER JOIN
        (SELECT f.feed_id, t.*
        FROM tag t
        INNER JOIN tag_feed f ON f.tag_id = t.tag_id) r
        ON r.feed_id = z.feed_id
    WHERE z.zzim_type = 'LIKE'
    GROUP BY r.tag_text, z.member_id;
</select>
```

## 3. 구현
사용자 기반의 협업 필터링 기법을 사용하여 자신과 비슷한 성향의 회원의 내용을 가져옵니다.

### 1. csv 데이터 생성
기계 학습에 필요한 데이터를 생성합니다. 각 Line의 내용은 (회원 Id),(태그 텍스트 id),(선호 점수)입니다.  
`회원 id`와 `태그 텍스트 id`는 String값이기 때문에 .hashCode()의 값을 가져왔으며, 선호 점수는 좋아요를 누른 피드 내의 태그 개수가 주어진 상태에서 학습을 위한 스케일링을 위해 `Min-Max Scaling` 기법을 사용하였습니다. 이는 데이터의 범위를 정하고 정규화하여 학습의 정확성을 더 높이는 것에 의의가 있습니다.

1) FeedRecommendationMemberId.initData
```
private static HashMap<Long, String> members;
private static HashMap<Long, String> tagTexts;
private static final String filePath = "src/main/java/com/kube/noon/feed/service/recommend/member_like_tags.csv";

public static void initData(List<MemberLikeTagDto> memberLikeTagDtoList) {
    // Hash -> String으로 변환하기 위한 데이터값 삽입
    members = new HashMap<>();
    tagTexts = new HashMap<>();

    memberLikeTagDtoList = MinMaxScaler.tagCountScaler(memberLikeTagDtoList);

    try (FileWriter writer = new FileWriter(filePath)) {
        for (MemberLikeTagDto data : memberLikeTagDtoList) {
            String memberId = data.getMemberId();
            String tagText = data.getTagText();
            String row = memberId.hashCode() + "," + tagText.hashCode() + "," + data.getTagCount();

            members.put((long) memberId.hashCode(), memberId);
            tagTexts.put((long) tagText.hashCode(), tagText);

            writer.append(row);
            writer.append("\n");
        }

        System.out.println("CSV file is generated");

    } catch (IOException e) {
        System.out.println("Exception during generating CSV file  : " + e.getMessage());
        e.printStackTrace();
    }
}
```

2) MinMaxScaler.tagCountScaler
```
public class MinMaxScaler {

    public static List<MemberLikeTagDto> tagCountScaler(List<MemberLikeTagDto> memberLikeTagDtoList) {
        Comparator comparator = new Comparator<MemberLikeTagDto>() {
            @Override
            public int compare(MemberLikeTagDto o1, MemberLikeTagDto o2) {
                if(o1.getTagCount() > o2.getTagCount()) {
                    return 1;
                } else if(o1.getTagCount() < o2.getTagCount()) {
                    return -1;
                } else {
                    return 0;
                }
            }
        };

        double min = Double.MAX_VALUE;
        double max = Double.MIN_VALUE;

        try {
            MemberLikeTagDto minDto = (MemberLikeTagDto) memberLikeTagDtoList.stream().min(comparator).orElse(new MemberLikeTagDto());
            MemberLikeTagDto maxDto = (MemberLikeTagDto) memberLikeTagDtoList.stream().max(comparator).orElse(new MemberLikeTagDto());
            min = minDto.getTagCount();
            max = maxDto.getTagCount();
        } catch (Exception e) {
            System.out.println("error");
            e.printStackTrace();
        }

        double finalMin = min;
        double finalMax = max;

        memberLikeTagDtoList.stream().forEach(s -> {
            double x = s.getTagCount();
            double scaleNum = Math.round(((x - finalMin) * (5.0 - 1.0) / (finalMax - finalMin) + 1.0) * 10) / 10.0;

            s.setTagCount(scaleNum);
        });

        return memberLikeTagDtoList;
    }
}
```
### 2. Model 생성
위와 같이 데이터를 생성하면 해당 위치에 `member_like_tags.csv`이 생성될 것입니다. 이 데이터를 이용하여 학습 모델을 하나 만듭니다.
```
public static List<String> getMemberLikeTagsRecommendation(String memberId) {
    List<String> memberIdList = new ArrayList<>();

    try {
        DataModel model = new FileDataModel(new File(filePath));    // 1) 

        UserSimilarity similarity = new PearsonCorrelationSimilarity(model);   // 2)
        UserNeighborhood neighborhood = new NearestNUserNeighborhood(2, similarity, model);   // 3)
        UserBasedRecommender recommender = new GenericUserBasedRecommender(model, neighborhood, similarity);   // 4)

        long[] mostSimlarUserIds = recommender.mostSimilarUserIDs(memberId.hashCode(), 3); // 5)

        for (long userId : mostSimlarUserIds) {
            memberIdList.add(members.get(userId));
        }

    } catch (Exception e) {
        e.printStackTrace();
    }

    return memberIdList;
}
```
1. 파일을 통해 데이터 모델을 하나 생성합니다.

2. 데이터 간의 유사도를 측정하고 이 결과를 생성합니다. 여기서는 `피어슨 상관 계수`를 계산하여 회원들간의 상관 관계를 측정하고 그 결과를 생성하였습니다.

3. 2의 결과 중 결과가 가장 비슷한 데이터을 모아둔 결과를 생성합니다.

4. 1 ~ 3의 결과를 통해 사용자 기반의 추천기를 하나 생성합니다.

5. 주어진 회원과 결과가 가장 비슷하게 나온 회원들을 가져옵니다.

### 3. 결과
이렇게 나온 회원 목록은 하나의 건물에 대한 피드 목록을 조회할 때 이 회원이 좋아요를 눌렀던 피드를 우선적으로 보여줄 때 사용합니다. 만약 결과가 나오지 않았다면 본래 구현한대로 빌딩에 대한 피드 목록만 보여줍니다.

1) JPA : FeedRepository

```
/**
* 빌딩 내 건물 중 member가 좋아요를 누른 내용을 우선 정렬한다.
* @param member 좋아요를 누른 회원
* @param building 건물 번호
* @return
*/
@Query(value = """
        SELECT f.*
        FROM feed f
        LEFT JOIN (
            SELECT z.feed_id
            FROM zzim z
            WHERE z.zzim_type = 'LIKE'
                AND z.member_id = :#{#member.memberId}
                AND z.activated = true
        ) liked_feeds
        ON f.feed_id = liked_feeds.feed_id
        WHERE f.building_id = :#{#building.buildingId}
            AND f.activated = true
        ORDER BY liked_feeds.feed_id IS NULL, f.written_time;
        """, nativeQuery = true)
List<Feed> findFeedWithLikesFirst(@Param("member") Member member, @Param("building") Building building);
```

2) FeedServiceImpl
```
@Override
public List<FeedSummaryDto> getFeedListByBuilding(String memberId, int buildingId, int page, int pageSize) {
    Pageable pageable = PageRequest.of(page, pageSize);

    Building building = Building.builder().buildingId(buildingId).build();
    List<Feed> entities = new ArrayList<>();

    FeedRecommendationMemberId.initData(feedMyBatisRepository.getMemberLikeTag());
    List<String> memberIdList = FeedRecommendationMemberId.getMemberLikeTagsRecommendation(memberId);

    System.out.println("size : " + memberIdList.size());

    // 추천 맴버가 없다면 빌딩 그대로 보여주기
    if(memberIdList == null || memberIdList.isEmpty()) {
        entities = feedRepository.findByBuildingAndActivatedTrueOrderByWrittenTimeDesc(building, pageable);
    } else {
        System.out.println("recommend start");
        Random rand = new Random();
        String recommandMemberId = memberIdList.get(rand.nextInt(memberIdList.size() - 1));
        Member recommandMember = Member.builder().memberId(recommandMemberId).build();


        entities = feedRepository.findFeedWithLikesFirst(recommandMember, building, pageable);
        Optional<Member> recommendMemberInfo = memberRepository.findMemberById(recommandMemberId);
        String recommendMemberNickname = recommendMemberInfo.orElse(Member.builder().nickname("Error").build()).getNickname();

        List<Integer> recommandMemberFeedIdList = zzimRepository.getFeedIdByMemberIdAndZzimType(recommandMemberId, ZzimType.LIKE);

        for (Feed feed : entities) {
            if(recommandMemberFeedIdList.contains(feed.getFeedId())) {
                feed.setRecommendMember(recommendMemberNickname);
            }
        }
    }

    List<FeedSummaryDto> feedListByBuilding = setFeedSummaryDtoInfo(memberId, FeedSummaryDto.toDtoList(entities));

    return feedListByBuilding;
}
```

## 참고 자료
[mahout homepage](https://mahout.apache.org/)

[Mahout으로 빠르게 추천 시스템 구현하기](https://velog.io/@peppermint100/Mahout%EC%9C%BC%EB%A1%9C-%EB%B9%A0%EB%A5%B4%EA%B2%8C-%EC%B6%94%EC%B2%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)

[mahout-integreation 0.13.0 API](https://mahout.apache.org/docs/0.13.0/api/docs/mahout-integration/)

[mahout-mr 0.13.0 API](https://mahout.apache.org/docs/0.13.0/api/docs/mahout-mr/)

[[Python/ML] 스케일링(Scaling) Min-Max Scaling / Standard Scaling](https://leehah0908.tistory.com/2)