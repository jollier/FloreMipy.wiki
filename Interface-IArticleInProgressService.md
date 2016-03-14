
        List<ArticleInProgressDto> findAllArticleInProgressByArticleId(int id);
	
	ArticleInProgressDto findArticleInProgressById(int id);
	
	ArticleInProgressDto createArticleInProgressForArticleId(ArticleInProgressDto articleInProgressDto, int idArticle);
	
	void updateArticleInProgress(ArticleInProgressDto articleInProgressDto);
	
	void deleteArticleInProgress(ArticleInProgressDto articleInProgressDto);