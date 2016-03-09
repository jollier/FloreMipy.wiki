void save(Article art);

        void deleteArticle(ArticleDto articleDto);

	List<ArticleLightDto> findAllArticlesLightByCategory(String cat);

	ArticleLightDto findArticleLightById(int id);

	List<ArticleLightDto> findAllDto();
	
	List<ArticleDto> findAll();
	
	ArticleDto findArticleById(int id);
	
	ArticleDto createNewArticle(ArticleDto newArticle);
//nouveaux services ajoutés le 09/03

        void updateArticle(ArticleDto articleDto);

        ArticleDto findArticleByName(String name);





